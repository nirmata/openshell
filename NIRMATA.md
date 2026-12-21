# Nirmata build of OpenShell

This fork adds declarative sandboxes for Kubernetes: the `OpenShellSandbox`,
`OpenShellSandboxTemplate`, and `OpenShellProvider` resources in
`openshell.ai/v1alpha1`, applied to gateway workspaces by the Go controller in
[nirmata/openshell-kubernetes-controllers](https://github.com/nirmata/openshell-kubernetes-controllers).
This repository carries the gateway changes the controller depends on, the
runbook, and the walkthrough. Everything else is upstream
[OpenShell](https://github.com/ai-openshell/openshell).

The resources are experimental, and their fields can change.

## Install

The controller needs this fork's gateway, which adds workspace managers and
sandbox deletes pinned to an ID. The sandbox and supervisor images are
upstream's, for the commit this fork is based on.

```shell
helm install openshell oci://ghcr.io/nirmata/charts/openshell --version VERSION \
  --namespace openshell --create-namespace
helm install openshell-controller \
  oci://ghcr.io/nirmata/openshell-kubernetes-controllers/charts/openshell-sandbox-controller \
  --version CONTROLLER_VERSION --namespace openshell-controller --create-namespace \
  --set gateway.url=https://openshell.openshell.svc:8080 \
  --set gateway.tls.secretName=openshell-controller-tls \
  --set "secretsNamespaces={agents}"
kubectl label namespace agents openshell.ai/workspace=agents
```

[nirmata/runbook.md](nirmata/runbook.md) is the runbook to share with
operators.
[examples/kubernetes-sandbox-crd](examples/kubernetes-sandbox-crd/README.md)
walks through the whole setup. The controller repository documents its chart's
values.

## Patches

`nirmata/main` is upstream `main` plus these changes, in this order. Keep each
one a single commit so the branch rebases cleanly.

| Change | Area |
|---|---|
| Per-workspace managers for sandboxes, templates, and providers | Gateway |
| Kubernetes sandbox walkthrough | Docs |
| Sandbox deletes pinned to an expected sandbox ID | Gateway, proto |
| In-cluster runbook against a gateway built from the checkout | Tests |
| Workspace managers shown in `workspace get` | Gateway, CLI |
| Workspace provisioners that manage the workspaces they create | Gateway |
| Namespaces that opt in with a label, admission policy, and readiness | Docs, tests |
| Nirmata images, charts, and release workflow | Fork only |
| Gateway image built with vendored Z3 | Packaging |
| Argo CD delivery check in the runbook | Tests |
| cert-manager settings for a parent chart: client Certificate, JWT hook, CA duration | Helm chart |

## Planned

- **A workspace-wide status stream.** The controller polls each settled
  sandbox every `settledObservationSeconds`, and opens a per-sandbox
  `WatchSandbox` stream only while a sandbox changes state. A gateway RPC that
  streams every sandbox change in a workspace would replace the polling, and
  would show changes made outside the controller at once. It changes the
  public API, so it needs a proto change in the gateway and the SDK.

## Release

Push a tag on `nirmata/main`. `.github/workflows/nirmata-release.yml` builds
the gateway image for amd64 and arm64, pushes it to
`ghcr.io/nirmata/openshell`, pushes the gateway chart to
`oci://ghcr.io/nirmata/charts`, and then creates a GitHub release. The
controller's image and chart are published from its own repository.

Tags follow this convention, and the workflow rejects any other:

| Kind | Tag | GitHub release |
|---|---|---|
| Production | `vX.Y.Z-nirmata.N` | Marked latest |
| Development | `vX.Y.Z-nirmata.N-rc.M` | Marked prerelease |

- `X.Y.Z` is the upstream version that `main` is building toward: the version
  of upstream's newest tag, such as `0.1.11` for `v0.1.11-pre.2`.
- `N` counts Nirmata releases on that upstream release, from 1.
- `M` counts the candidates for production release `N`, from 1. Promote a
  candidate by tagging the same commit `vX.Y.Z-nirmata.N`.

The runbook installs the latest production release, or the newest release of
either kind for development. The earlier `v0.1.11-nirmata.rcN` tags predate
this convention and have no GitHub release.

Before tagging, run the in-cluster runbook, which builds the gateway from the
checkout and installs the published controller chart:

```shell
E2E_ARGOCD=1 bash examples/kubernetes-sandbox-crd/demo.sh
```

## Sync with upstream

`main` mirrors upstream `main`; don't commit to it.

```shell
git fetch upstream
git checkout main && git merge --ff-only upstream/main && git push origin main
git checkout nirmata/main && git rebase main
cargo test -p openshell-server
E2E_ARGOCD=1 bash examples/kubernetes-sandbox-crd/demo.sh
git push --force-with-lease origin nirmata/main
```

Regenerate `Cargo.lock` with `cargo build` if the rebase conflicts on it.
