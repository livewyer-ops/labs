<!-- omit from toc -->
# GitOps vs the HPA - Demo Code

The code used for the demonstrations in the blog post [Who Owns Replicas? Lessons from Spotify's Login Outage](https://livewyer.io/blog/who-owns-replicas-lessons-from-spotifys-login-outage/) is located in this directory.

It rebuilds the conflict behind Spotify's 29th September 2026 outage: Argo CD and a `HorizontalPodAutoscaler` (HPA) both writing `spec.replicas`, an ignore rule which only covers one workload kind, and a migration from a `Deployment` to an Argo Rollouts `Rollout`. Each demo ends with what we saw on our own run.

- [Demo Setup](#demo-setup)
  - [Create a Cluster](#create-a-cluster)
  - [Install metrics-server, Argo Rollouts, and Argo CD](#install-metrics-server-argo-rollouts-and-argo-cd)
  - [The Workload](#the-workload)
- [Demo 1 - A Sync Resets an Ignored Field](#demo-1---a-sync-resets-an-ignored-field)
- [Demo 2 - RespectIgnoreDifferences](#demo-2---respectignoredifferences)
- [Demo 3 - Migrating to a Rollout With a Deployment-Only Rule](#demo-3---migrating-to-a-rollout-with-a-deployment-only-rule)
- [Demo 4 - Covering the Rollout](#demo-4---covering-the-rollout)
- [Clean up](#clean-up)
- [Things We Hit Along the Way](#things-we-hit-along-the-way)

## Demo Setup

This demo was tested with kind `v0.32.0` (Kubernetes `v1.36.1`), Argo CD `v3.6.4` (chart `10.20.6`), Argo Rollouts `v1.10.2` (chart `2.43.12`), and metrics-server `0.9.0` (chart `3.14.0`). Everything runs on a laptop; the cluster used about 2 GB of memory.

You also need `kubectl`, `helm`, and the [`argocd` CLI](https://argo-cd.readthedocs.io/en/stable/cli_installation/).

### Create a Cluster

```bash
kind create cluster --name replicas-demo
```

### Install metrics-server, Argo Rollouts, and Argo CD

```bash
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

helm install metrics-server metrics-server/metrics-server \
--namespace kube-system \
--version 3.14.0 \
-f values/metrics-server.yaml

helm install argo-rollouts argo/argo-rollouts \
--namespace argo-rollouts --create-namespace \
--version 2.43.12

helm install argocd argo/argo-cd \
--namespace argocd --create-namespace \
--version 10.20.6 \
-f values/argo-cd.yaml
```

The demos use the `argocd` CLI in core mode, which talks to the cluster through your kubeconfig and needs the current namespace set to `argocd`:

```bash
kubectl config set-context --current --namespace=argocd
```

### The Workload

The workload in [`apps/`](apps/) is a container which burns CPU, so the HPA always wants its maximum of 6 replicas. The manifest sets `replicas: 2`, the HPA's minimum, as many charts do. There are two copies of it: one as a `Deployment` and one as a `Rollout`.

Each Argo CD `Application` in [`argocd/`](argocd/) is one step in the story, and applying the next one changes the `Application` in place. All of them pull from this repository, so you do not need a fork.

Keep a watch running in a second terminal:

```bash
watch -n2 kubectl -n login get deploy,rollout,hpa,pods
```

## Demo 1 - A Sync Resets an Ignored Field

The first `Application` ignores `/spec/replicas` on every `Deployment`, without the `RespectIgnoreDifferences` sync option.

```bash
kubectl apply -f argocd/1-deployment.yaml
```

Wait about a minute for the HPA to scale the `Deployment` to 6. Argo CD reports the `Application` as `Synced`, because the ignore rule hides the difference. Then sync it, as any unrelated change would:

```bash
argocd app sync login --core
```

**What we saw:** the `Deployment` went from 6 replicas to 2 within two seconds, and the HPA took around 25 seconds to bring it back to 6. We saw the same drop when the sync came from a new commit (an annotation on the HPA) instead of the CLI.

```text
Scaled down replica set login-67459bfd7f from 6 to 2
```

## Demo 2 - RespectIgnoreDifferences

The second `Application` adds the `RespectIgnoreDifferences=true` sync option.

```bash
kubectl apply -f argocd/2-deployment-respect.yaml
```

Wait for 6 replicas again, then sync:

```bash
argocd app sync login --core
```

**What we saw:** the `Deployment` stayed at 6, both for a CLI sync and for an automated sync triggered by a new commit.

## Demo 3 - Migrating to a Rollout With a Deployment-Only Rule

The third `Application` points at the `Rollout` copy of the workload, with the HPA retargeted to it, but keeps the ignore rule for `Deployment` only.

```bash
kubectl apply -f argocd/3-rollout.yaml
```

**What we saw:**

- **The cutover dropped capacity.** Argo CD pruned the `Deployment`, all six of its pods stopped at once, nothing was running for a few seconds, and the new `Rollout` started from the manifest's 2. With no CPU metrics yet for the new pods, the HPA needed about a minute to get back to 6. `RespectIgnoreDifferences` was set, but Argo CD only applies it to resources which already exist.
- **Self-heal then fought the HPA.** Less than 30 seconds after the HPA reached 6, Argo CD's self-heal reset the `Rollout` to 2. It kept doing so, 54 seconds later, then 162, then every 300 seconds, which matches the application controller's default self-heal backoff (2 seconds, tripling each time, capped at 300). Each reset left 2 pods serving for around 20 seconds.

To see who wrote the field, check `managedFields` straight after a reset:

```bash
kubectl -n login get rollout login -o yaml --show-managed-fields | grep -B3 -A12 'manager:'
```

Within a second of a reset it named `argocd-controller`; once the HPA had scaled back up, it named `kube-controller-manager` with the `scale` subresource.

## Demo 4 - Covering the Rollout

The fourth `Application` adds an ignore rule for `argoproj.io` `Rollout` alongside the `Deployment` one. To see the migration with the right rules in place, go back to the `Deployment` first, wait for 6 replicas, then apply it:

```bash
kubectl apply -f argocd/1-deployment.yaml
# wait for 6 replicas
kubectl apply -f argocd/4-rollout-ignored.yaml
```

**What we saw:**

- **No more resets.** Argo CD reported the `Application` as `Synced`, and the `Rollout` stayed at 6 for the six and a half minutes we watched, past the 300-second self-heal cap.
- **The cutover still dropped capacity.** All six `Deployment` pods stopped at once, nothing was running for a few seconds, and the `Rollout` started from 2. The HPA had it back at 6 after about 40 seconds. The ignore rules cannot prevent this, because the `Rollout` is a new object; the old workload has to keep serving until the new one has scaled up.

## Clean up

```bash
kind delete cluster --name replicas-demo
```

## Things We Hit Along the Way

- **A raw sync operation skips the app's sync options.** The `argocd` CLI and automated syncs copy the `Application`'s sync options into the sync operation. When we triggered a sync by writing `operation` on the `Application` directly, without `syncOptions`, `RespectIgnoreDifferences` did not apply and the `Deployment` dropped to 2. Custom tooling which starts syncs through the API needs to pass the options itself.
- **New pods have no metrics for the first 30 to 40 seconds.** The HPA logs `FailedGetResourceMetric` until metrics-server has a sample, so a workload reset to its minimum takes longer to recover than the 15-second HPA loop suggests.
- **The self-heal backoff is configurable.** The application controller's `--self-heal-backoff-timeout-seconds`, `--self-heal-backoff-factor`, and `--self-heal-backoff-cap-seconds` flags set the 2, 3, and 300 defaults.
