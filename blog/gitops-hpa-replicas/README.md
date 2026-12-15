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
- [Demo 5 - Ignoring What the HPA Owns](#demo-5---ignoring-what-the-hpa-owns)
- [Demo 6 - Keeping the Old Deployment Serving](#demo-6---keeping-the-old-deployment-serving)
- [Demo 7 - Adopting the Deployment With workloadRef](#demo-7---adopting-the-deployment-with-workloadref)
- [Demo 8 - Refusing Replica Decreases](#demo-8---refusing-replica-decreases)
- [Demo 9 - A Sync Window as a Kill Switch](#demo-9---a-sync-window-as-a-kill-switch)
- [Demo 10 - Taking a Workload off the HPA](#demo-10---taking-a-workload-off-the-hpa)
- [Demo 11 - Removing replicas from the Manifest](#demo-11---removing-replicas-from-the-manifest)
- [Detection: What kube-state-metrics Shows](#detection-what-kube-state-metrics-shows)
- [Clean up](#clean-up)
- [Things We Hit Along the Way](#things-we-hit-along-the-way)

## Demo Setup

This demo was tested with kind `v0.32.0` (Kubernetes `v1.36.1`), Argo CD `v3.6.4` (chart `10.20.6`), Argo Rollouts `v1.10.2` (chart `2.43.12`), and metrics-server `0.9.0` (chart `3.14.0`). Everything runs on a laptop; the cluster used about 2 GB of memory.

You also need `kubectl`, `helm`, `jq` (for one variant of Demo 11), and the [`argocd` CLI](https://argo-cd.readthedocs.io/en/stable/cli_installation/).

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
- **Self-heal then fought the HPA.** About 30 seconds after the HPA reached 6, Argo CD's self-heal reset the `Rollout` to 2. It kept doing so, 54 seconds later, then 162, then every 300 seconds, which matches the application controller's default self-heal backoff (2 seconds, tripling each time, capped at 300). Each reset left 2 pods serving for around 20 seconds.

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

## Demo 5 - Ignoring What the HPA Owns

Demos 3 and 4 key the ignore rule on the workload kind. The fifth `Application` keys it on the field's owner instead: it ignores every field which `kube-controller-manager`, the process the HPA runs in, last wrote, whatever the kind.

```yaml
ignoreDifferences:
  - group: "*"
    kind: "*"
    managedFieldsManagers:
      - kube-controller-manager
```

Start from the `Deployment`, wait for 6 replicas, then migrate:

```bash
kubectl apply -f argocd/2-deployment-respect.yaml
# wait for 6 replicas
kubectl apply -f argocd/5-rollout-owner-ignored.yaml
```

**What we saw:**

- **No resets, with no rule naming `Rollout`.** The `Rollout` stayed at 6 for the eight minutes we watched, past the 300-second self-heal cap, and Argo CD reported the `Application` as `Synced`.
- **The cutover still dropped capacity.** Nothing was serving for about five seconds, 2 pods until around 38 seconds, and 6 after 53.

## Demo 6 - Keeping the Old Deployment Serving

The capacity drop in demos 3 to 5 comes from Argo CD pruning the `Deployment` in the same sync which creates the `Rollout`. The sixth `Application` deploys the same `Deployment` with the `argocd.argoproj.io/sync-options: Prune=false` annotation, so it is left running when it leaves git:

```bash
kubectl apply -f argocd/6-deployment-keep.yaml
# wait for 6 replicas
kubectl apply -f argocd/5-rollout-owner-ignored.yaml
```

**What we saw:**

- **No drop at all.** The `Deployment` kept its 6 pods, the `Rollout` reached 6 within 23 seconds, and the serving count never fell below 6 across two runs. Argo CD reported the `Application` as `Synced`, with the `Deployment` marked `PruneSkipped`.
- **Removing the old workload is a separate step.** Once the `Rollout` was at 6, deleting the `Deployment` by hand took the serving count from 12 to 6.

```bash
kubectl -n login delete deployment login
```

## Demo 7 - Adopting the Deployment With workloadRef

Argo Rollouts can reference an existing `Deployment` with `spec.workloadRef` and scale it down as the `Rollout` comes up. The seventh `Application` keeps the `Deployment` in git and adds a `Rollout` with `scaleDown: progressively`:

```bash
kubectl apply -f argocd/2-deployment-respect.yaml
# wait for 6 replicas
kubectl apply -f argocd/7-rollout-workloadref.yaml
```

**What we saw:** within three seconds the Rollouts controller had scaled the `Deployment` down, and the serving count fell to 4 in one run and 2 in another, with 6 back after about 40 seconds. `progressively` keeps the `Deployment` at the `Rollout`'s desired count minus its available pods, and the `Rollout`'s desired count starts from the manifest's 2. The handover protects the number the `Rollout` starts with, not the number the old workload was running.

## Demo 8 - Refusing Replica Decreases

[`policy/replicas-guard.yaml`](policy/replicas-guard.yaml) is a `ValidatingAdmissionPolicy` which refuses any update that lowers `spec.replicas` on a `Deployment` or `Rollout` in a namespace labelled `replicas-guard=on`. It matches the `deployments` and `rollouts` resources but not their `/scale` subresource, which is how the HPA scales them, so the autoscaler is unaffected.

```bash
kubectl apply -f argocd/2-deployment-respect.yaml
# wait for 6 replicas
kubectl label ns login replicas-guard=on
kubectl apply -f policy/replicas-guard.yaml
kubectl apply -f argocd/3-rollout.yaml
```

**What we saw:**

- **A direct scale-down was refused, and `kubectl scale` was not.** Patching `spec.replicas` from 6 to 2 was denied; scaling through the subresource to 5 went through.
- **Argo CD's reset was refused, loudly.** The HPA scaled the `Rollout` to 6 and it stayed there. The `Application` went `OutOfSync` with a `SyncError` condition naming the policy and the requester:

  ```text
  rollouts.argoproj.io "login" is forbidden: ValidatingAdmissionPolicy 'replicas-guard' with binding 'replicas-guard' denied request: spec.replicas may only be lowered by the autoscaler: 6 -> 2 requested by system:serviceaccount:argocd:argocd-application-controller
  ```

- **The cutover was not covered.** The policy only checks updates, so creating the `Rollout` at 2 and pruning the `Deployment` went through as in demo 3.

Clean up before the next demo:

```bash
kubectl delete -f policy/replicas-guard.yaml
kubectl label ns login replicas-guard-
```

## Demo 9 - A Sync Window as a Kill Switch

With demo 3's `Application` resetting the `Rollout`, add a deny sync window to the project. Manual syncs stay allowed:

```bash
argocd proj windows add default --core \
--kind deny --schedule "* * * * *" --duration 1h \
--applications login --manual-sync \
--description "incident kill switch"
```

**What we saw:**

- **The resets stopped.** The `Rollout` stayed at 6 for the seven minutes we watched.
- **A manual sync still re-applied the fault.** `argocd app sync login --core` went through during the window and set the `Rollout` back to 2. The window pauses automation; it does not make the manifest safe to sync.

Remove the window afterwards:

```bash
argocd proj windows delete default 0 --core
```

## Demo 10 - Taking a Workload off the HPA

Demo 5's rule ignores whatever `kube-controller-manager` last wrote. That ownership does not move when the HPA is deleted, so a workload taken off the HPA keeps ignoring `replicas` until something else writes the field.

Start from a fresh `login` namespace with the owner rule on the `Deployment`, and wait for 6 replicas:

```bash
kubectl apply -f argocd/10-deployment-owner-ignored.yaml
```

Then point the `Application` at [`apps/deployment-no-hpa/`](apps/deployment-no-hpa/), which has no HPA and sets `replicas: 3`:

```bash
kubectl apply -f argocd/10-deployment-hpa-removed.yaml
```

Check who last wrote `replicas` through the `scale` subresource:

```bash
kubectl -n login get deploy login --show-managed-fields \
-o jsonpath='{.metadata.managedFields[?(@.subresource=="scale")].manager}'
```

Hand the field back with one manual scale, then drift it to check that Argo CD now enforces git:

```bash
kubectl -n login scale deploy login --replicas=3
kubectl -n login scale deploy login --replicas=5
```

**What we saw:**

- **The new count in git was never applied.** Argo CD pruned the HPA, but the `Deployment` stayed at 6 for the six minutes we watched, with `kube-controller-manager` still owning `replicas`. The `Application` reported `Synced` throughout, because the ignored field was the only difference.
- **One manual scale handed the field back.** After `kubectl scale --replicas=3`, the `scale` entry named `kubectl`. Scaling to 5 was reset to 3 by self-heal within five seconds, and `argocd-controller` became the owner of `replicas`.
- **The same happens with a commit.** We also removed the HPA and changed `replicas` in two commits to the same path instead of switching paths. Each commit left the `Deployment` at 6 and Argo CD did not start a sync for either; after one `kubectl scale`, the next commit's count was applied.

## Demo 11 - Removing replicas from the Manifest

The Kubernetes documentation recommends leaving `spec.replicas` out of the manifest once an HPA owns it, and `helm create` already does this when autoscaling is on. [`apps/deployment-hpa-owned/`](apps/deployment-hpa-owned/) is the same workload without `replicas`. The question is what happens to a running `Deployment` on the commit which removes the field.

Argo CD applies client-side by default, and client-side apply records what it sent in the `kubectl.kubernetes.io/last-applied-configuration` annotation. A field which is in that annotation but not in the new manifest is deleted, and a `Deployment` without `replicas` defaults to 1.

Each variant starts from a fresh `login` namespace at 6 replicas, switches the `Application` to the new path, waits, and then syncs as any unrelated change would:

```bash
kubectl apply -f argocd/1-deployment.yaml            # wait for 6 replicas
kubectl apply -f argocd/11-deployment-hpa-owned.yaml
argocd app sync login --core
```

The variants:

- **Ignore rule kept:** [`11-deployment-hpa-owned.yaml`](argocd/11-deployment-hpa-owned.yaml), starting from Demo 1.
- **Ignore rule kept, with `RespectIgnoreDifferences`:** [`11-deployment-hpa-owned-respect.yaml`](argocd/11-deployment-hpa-owned-respect.yaml), starting from Demo 2.
- **Ignore rule dropped in the same change:** [`11-deployment-hpa-owned-no-rule.yaml`](argocd/11-deployment-hpa-owned-no-rule.yaml), starting from Demo 1.
- **The rule dropped after the `RespectIgnoreDifferences` step:** the `-respect` variant, a sync, then the `-no-rule` variant.
- **Server-side apply:** [`11-deployment-hpa-owned-ssa.yaml`](argocd/11-deployment-hpa-owned-ssa.yaml) drops the rule and adds `ServerSideApply=true`, starting from Demo 1.
- **The annotation stripped by hand first:** remove `replicas` from the last-applied annotation, then apply the `-no-rule` variant, starting from Demo 1:

  ```bash
  la=$(kubectl -n login get deploy login \
  -o jsonpath='{.metadata.annotations.kubectl\.kubernetes\.io/last-applied-configuration}' \
  | jq -c 'del(.spec.replicas)')
  kubectl -n login annotate deploy login --overwrite \
  kubectl.kubernetes.io/last-applied-configuration="$la"
  ```

**What we saw** (one run of each):

- **Ignore rule kept:** nothing happened for the two and a half minutes we watched, because the only difference was the ignored field, and the annotation still held `replicas: 2`. The next sync took the `Deployment` from 6 to 1, lower than Demo 1's reset to 2, and the HPA needed about 40 seconds to get back to 6.
- **With `RespectIgnoreDifferences`:** no drop. The sync wrote the live count into the annotation, which then held `replicas: 6`.
- **Rule dropped in the same change:** the `Application` went `OutOfSync` at once, and the automated sync took the `Deployment` from 6 to 1 within two seconds. The HPA took about 45 seconds to recover.
- **Rule dropped after the `RespectIgnoreDifferences` step:** 6 to 1 again, because the annotation still held `replicas`. Recovery took about 40 seconds.
- **Server-side apply:** no drop through the switch or the sync. The sync removed the last-applied annotation, and afterwards `kube-controller-manager` (through the `scale` subresource) was the only manager of `replicas`.
- **Annotation stripped by hand:** no drop through the switch or the sync.

```text
Scaled down replica set login-67459bfd7f from 6 to 1
```

## Detection: What kube-state-metrics Shows

We installed kube-state-metrics (chart `9.1.1`, app `2.20.0`) and read its metrics during a demo 1 reset:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install ksm prometheus-community/kube-state-metrics -n kube-system --version 9.1.1
kubectl get --raw /api/v1/namespaces/kube-system/services/ksm-kube-state-metrics:8080/proxy/metrics \
| grep -E 'kube_(horizontalpodautoscaler_status_desired_replicas|deployment_spec_replicas)\{.*namespace="login"'
```

**What we saw:** straight after the reset, `kube_deployment_spec_replicas` was 2 and `kube_horizontalpodautoscaler_status_desired_replicas` was 6. Three seconds later both read 4, because the HPA had recalculated from the 2 pods it could see, and they agreed from then on. An alert on "the HPA wants more than the workload has, for N minutes" would not have fired. The events were more useful: every change the HPA makes comes with a `SuccessfulRescale` event, and the reset produced a `Scaled down replica set` event with no `SuccessfulRescale` beside it.

## Clean up

```bash
kind delete cluster --name replicas-demo
```

## Things We Hit Along the Way

- **A raw sync operation skips the app's sync options.** The `argocd` CLI and automated syncs copy the `Application`'s sync options into the sync operation. When we triggered a sync by writing `operation` on the `Application` directly, without `syncOptions`, `RespectIgnoreDifferences` did not apply and the `Deployment` dropped to 2. Custom tooling which starts syncs through the API needs to pass the options itself.
- **New pods have no metrics for the first 30 to 40 seconds.** The HPA logs `FailedGetResourceMetric` until metrics-server has a sample, so a workload reset to its minimum takes longer to recover than the 15-second HPA loop suggests.
- **The self-heal backoff is configurable.** The application controller's `--self-heal-backoff-timeout-seconds`, `--self-heal-backoff-factor`, and `--self-heal-backoff-cap-seconds` flags set the 2, 3, and 300 defaults.
- **Count serving pods, not running ones.** The demo workload ignores `SIGTERM`, so a deleted pod stays `Running` and `1/1` for its 30-second grace period. Our first cutover measurements counted those pods and made the drop look smaller than it was; filter out pods with a `deletionTimestamp`, or read the controllers' ready counts.
- **Reset between demos.** Demo 7 leaves the `Deployment` at 0 replicas, the ignore rule stops Argo CD restoring it, and an HPA does not scale a workload which is at 0. Delete the `Application` and the `login` namespace before starting another demo.
