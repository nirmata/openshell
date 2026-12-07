# Run OpenShell sandboxes from Kubernetes

This runbook installs the Nirmata build of OpenShell on a Kubernetes cluster
and runs agent sandboxes declared as Kubernetes resources. It takes about 15
minutes on a cluster that meets the requirements.

To run these steps against a release in a kind cluster and check each one,
use the example script:

```shell
E2E_RELEASE="$VERSION" E2E_CHART_REPO=oci://ghcr.io/nirmata/charts \
  E2E_CONTROLLER_VERSION="$CONTROLLER_VERSION" examples/kubernetes-sandbox-crd/demo.sh
```

## How it fits together

- The **gateway** runs in namespace `openshell` and creates sandboxes as pods
  through Agent Sandbox.
- The **controller** runs in namespace `openshell-controller`. It applies the
  `OpenShellSandbox`, `OpenShellSandboxTemplate`, and `OpenShellProvider`
  resources in each namespace labeled `openshell.ai/workspace=<workspace>` to
  that gateway workspace, and creates the workspace. This runbook uses
  namespace and workspace `agents`.
- The gateway makes the controller the **workspace manager** of each
  workspace it creates. Only the manager can change the sandboxes, templates,
  and providers in that workspace, so Kubernetes stays the source of truth.

## Before you start

You need:

- A Kubernetes cluster whose network plugin enforces NetworkPolicy, such as
  Cilium or Calico. Sandboxes run without it, but then nothing stops an agent
  from connecting out directly instead of through the sandbox supervisor,
  which applies the sandbox's network policy and adds provider credentials.
  kind's default network plugin doesn't enforce NetworkPolicy. To create a
  local cluster with
  [kind](https://kind.sigs.k8s.io/) and the
  [Cilium CLI](https://github.com/cilium/cilium-cli):

  ```shell
  printf 'kind: Cluster\napiVersion: kind.x-k8s.io/v1alpha4\nnetworking:\n  disableDefaultCNI: true\n' | kind create cluster --name openshell --config - && cilium install --version 1.18.1 --wait
  ```
- [cert-manager](https://cert-manager.io). The gateway chart uses it to keep a
  CA that can issue the controller its own client certificate:

  ```shell
  kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.18.2/cert-manager.yaml
  kubectl -n cert-manager rollout status deployment
  ```
- [Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox) v1.0.12 or
  later:

  ```shell
  kubectl apply -f https://github.com/kubernetes-sigs/agent-sandbox/releases/download/v1.0.12/sandbox.yaml
  kubectl -n agent-sandbox-system rollout status deployment
  ```

- kubectl, Helm 3.8 or later, and the
  [OpenShell CLI](https://github.com/ai-openshell/openshell#install).

Set the release to install. Releases are listed under
[Releases](https://github.com/nirmata/openshell/releases), and their charts and
images are public.

For production, use the latest production release:

```shell
VERSION=$(curl -fsSL https://api.github.com/repos/nirmata/openshell/releases/latest \
  | sed -n 's/.*"tag_name": *"v\([^"]*\)".*/\1/p')
echo "$VERSION"
```

To try a development release, use the newest release of either kind:

```shell
VERSION=$(curl -fsSL "https://api.github.com/repos/nirmata/openshell/releases?per_page=1" \
  | sed -n 's/.*"tag_name": *"v\([^"]*\)".*/\1/p')
echo "$VERSION"
```

To pin a release, set it directly, such as `VERSION=0.1.11-nirmata.4`.

`VERSION` sets the gateway. The controller is released separately from
[nirmata/openshell-kubernetes-controllers](https://github.com/nirmata/openshell-kubernetes-controllers),
with its own versions. That repository has no GitHub releases; its chart
versions are listed on the chart's
[package page](https://github.com/orgs/nirmata/packages/container/package/openshell-kubernetes-controllers%2Fcharts%2Fopenshell-sandbox-controller).
Pin one:

```shell
CONTROLLER_VERSION=0.1.0
```

## Install the gateway

Install the gateway chart with cert-manager, and list the controller's
identity, `CN=openshell-sandbox-controller`, as a workspace provisioner, so it
becomes the manager of each workspace it creates. You issue that certificate
when you install the controller:

```shell
cat > gateway-values.yaml <<'EOF'
certManager:
  enabled: true
gatewayConfig:
  openshell.gateway:
    workspace_provisioners: ["mtls:openshell-sandbox-controller"]
EOF
helm install openshell oci://ghcr.io/nirmata/charts/openshell --version "$VERSION" \
  -f gateway-values.yaml --namespace openshell --create-namespace --wait --timeout 8m
```

The chart also creates a client certificate, `CN=openshell-client`, in Secret
`openshell-client-tls`. You use it with the CLI, so the CLI can read workspace
`agents` but can't change it. Never give the controller's certificate to a
person or another tool: the gateway accepts changes from anyone who has it.

## Connect the CLI

The gateway has no external address, so reach it through a port-forward. Run
this in a second terminal and leave it running:

```shell
kubectl -n openshell port-forward svc/openshell 18080:8080
```

Back in the first terminal, register the gateway as `k8s` with the chart's
client certificate:

```shell
MTLS=~/.config/openshell/gateways/k8s/mtls
mkdir -p "$MTLS"
for f in ca.crt tls.crt tls.key; do
  kubectl -n openshell get secret openshell-client-tls \
    -o "jsonpath={.data.${f//./\\.}}" | base64 -d > "$MTLS/$f"
done
OPENSHELL_LOCAL_TLS_DIR=/nonexistent \
  openshell gateway add https://127.0.0.1:18080 --local --name k8s
openshell -g k8s status
```

`status` shows `Status: Connected`. `OPENSHELL_LOCAL_TLS_DIR=/nonexistent`
stops the CLI from replacing the files you just copied with the certificate of
a gateway installed on your machine.

The controller creates sandboxes in workspace `agents`, and CLI commands
without `--workspace` use a different, default workspace. To make `agents` the
default for this shell, so that `openshell -g k8s sandbox list` shows the
controller's sandboxes:

```shell
export OPENSHELL_WORKSPACE=agents
```

Commands in this runbook still pass `--workspace agents`, so they work without
it. To list sandboxes in every workspace, use `sandbox list --all-workspaces`.

## Install the controller

Issue the controller its own client certificate from the gateway chart's CA
issuer. It has the same `OU` role as the chart's client certificate:

```shell
kubectl apply -f - <<'EOF'
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: openshell-sandbox-controller
  namespace: openshell
spec:
  secretName: openshell-sandbox-controller-tls
  commonName: openshell-sandbox-controller
  subject:
    organizationalUnits: [openshell-user]
  privateKey:
    algorithm: ECDSA
    size: 256
  usages: [client auth, digital signature, key encipherment]
  issuerRef:
    name: openshell-ca-issuer
    kind: Issuer
EOF
kubectl -n openshell wait --for=condition=Ready certificate/openshell-sandbox-controller
```

Run the controller in its own namespace. If it ran in `agents`, deleting that
namespace would delete the controller before it could clean up the gateway
sandboxes. Copy the certificate there, and install the controller:

```shell
kubectl create namespace agents
kubectl label namespace agents openshell.ai/workspace=agents
kubectl create namespace openshell-controller
CTRL=$(mktemp -d)
for f in ca.crt tls.crt tls.key; do
  kubectl -n openshell get secret openshell-sandbox-controller-tls \
    -o "jsonpath={.data.${f//./\\.}}" | base64 -d > "$CTRL/$f"
done
kubectl -n openshell-controller create secret generic gateway-tls \
  --from-file="$CTRL/ca.crt" --from-file="$CTRL/tls.crt" --from-file="$CTRL/tls.key"
rm -rf "$CTRL"
helm install openshell-controller \
  oci://ghcr.io/nirmata/openshell-kubernetes-controllers/charts/openshell-sandbox-controller \
  --version "$CONTROLLER_VERSION" --namespace openshell-controller --wait \
  --set gateway.url=https://openshell.openshell.svc:8080 \
  --set gateway.tls.secretName=gateway-tls \
  --set "secretsNamespaces={agents}"
kubectl -n openshell-controller logs deployment/openshell-controller-openshell-sandbox-controller
```

The label opts namespace `agents` in and names its workspace, and
`secretsNamespaces` lets the controller read provider Secrets there. The chart
also installs the three CRDs and an admission policy that rejects OpenShell
resources in namespaces without the label. The log shows `Successfully
acquired lease`, and `created workspace` for workspace `agents`, once the
controller is running.

When cert-manager renews the controller's certificate, copy it to Secret
`gateway-tls` again. The controller reloads it without a restart.

Check that the CLI can't change the workspace:

```shell
openshell -g k8s sandbox create --workspace agents --name cli-write-check --detach -- true
```

The gateway rejects it: "this workspace is managed by another identity".

To see who manages the workspace, run `openshell -g k8s workspace get agents`.
The `Managers` line shows `mtls:openshell-sandbox-controller`.

## Add a namespace

Each team can have its own namespace and workspace. Label the namespace. If
its providers reference Secrets, also let the controller read them; a namespace
without such providers needs no RoleBinding:

```shell
kubectl create namespace team-b
kubectl label namespace team-b openshell.ai/workspace=team-b
kubectl create rolebinding openshell-controller-openshell-sandbox-controller-secrets -n team-b \
  --clusterrole=openshell-controller-openshell-sandbox-controller-openshell-controller-secrets \
  --serviceaccount=openshell-controller:openshell-controller-openshell-sandbox-controller
```

Instead of `kubectl create rolebinding`, you can add the namespace to
`secretsNamespaces` and upgrade the controller release. If you delete and
recreate a namespace, label it and create any RoleBinding again; with Argo CD,
keep both in the application that creates the namespace.

The controller watches namespaces, so within a few seconds
`openshell -g k8s workspace get team-b` shows the controller as its manager.
Two namespaces can't share a workspace: the namespace created first keeps it,
and resources in the other report `WorkspaceConflict`.

## Upgrade from the Rust controller

Releases `0.1.11-nirmata.3-rc.1` and earlier install a controller written in
Rust, from chart `oci://ghcr.io/nirmata/charts/openshell-sandbox-controller`.
Later releases replace it with the Go controller from
[nirmata/openshell-kubernetes-controllers](https://github.com/nirmata/openshell-kubernetes-controllers).
It has the same CRDs, certificate CN, Helm values, and resource names, so you
upgrade the existing release in place:

- Helm keeps the CRDs and your resources, and the controller keeps managing
  the workspaces it created.
- The Deployment, ServiceAccount, ClusterRoles, and RoleBindings keep their
  names, so the RoleBindings you created in
  [Add a namespace](#add-a-namespace) still work.
- The new controller uses the same Lease. During the rolling update, it waits
  for the old controller to release the Lease, so the two never run at once.

Keep the controller's certificate in Secret `gateway-tls`, and upgrade the
release to the Go chart with the values you installed it with:

```shell
helm upgrade openshell-controller \
  oci://ghcr.io/nirmata/openshell-kubernetes-controllers/charts/openshell-sandbox-controller \
  --version "$CONTROLLER_VERSION" --namespace openshell-controller --wait \
  --set gateway.url=https://openshell.openshell.svc:8080 \
  --set gateway.tls.secretName=gateway-tls \
  --set "secretsNamespaces={agents}"
kubectl -n openshell-controller logs deployment/openshell-controller-openshell-sandbox-controller
```

If you set `image.repository` or `image.tag`, drop them: the Go chart defaults
to its own image, `ghcr.io/nirmata/openshell-kubernetes-controllers/sandbox-controller`.
The log shows `Successfully acquired lease` once the new controller takes over.

What changes:

- The controller logs JSON lines.
- The pod has a liveness probe at `/healthz`, besides the readiness probe at
  `/readyz`.
- The controller ClusterRole also lets the controller patch
  `OpenShellSandboxTemplate` resources, and lets it record leader election
  Events in the release namespace.
- The chart adds the `metricsPort` value. The default, `0`, turns metrics off.

## Upgrade from 0.1.11-nirmata.2

Releases after `0.1.11-nirmata.2` rename the controller's chart and image from
`openshell-k8s-controller` to `openshell-sandbox-controller`. Upgrade the
existing release to the new chart. Helm replaces the controller's Deployment,
ServiceAccount, and RBAC, and keeps the CRDs and your resources.

Keep the controller's existing certificate in Secret `gateway-tls`. The
gateway recorded its CN, `openshell-k8s-controller`, as the manager of each
workspace the controller created, so a certificate with the new CN can't
change those workspaces. Keep `mtls:openshell-k8s-controller` in the gateway's
`workspace_provisioners` too.

1. Stop the old controller, so that two controllers never run at once:

   ```shell
   kubectl -n openshell-controller scale deployment \
     openshell-controller-openshell-k8s-controller --replicas=0
   ```

2. Upgrade the release to the new chart:

   ```shell
   helm upgrade openshell-controller \
     oci://ghcr.io/nirmata/openshell-kubernetes-controllers/charts/openshell-sandbox-controller \
     --version "$CONTROLLER_VERSION" --namespace openshell-controller --wait \
     --set gateway.url=https://openshell.openshell.svc:8080 \
     --set gateway.tls.secretName=gateway-tls \
     --set "secretsNamespaces={agents}"
   ```

3. Recreate each RoleBinding that you created with `kubectl create rolebinding`
   in [Add a namespace](#add-a-namespace). They name the old ClusterRole and
   ServiceAccount. Namespaces in `secretsNamespaces` need no change.

## Upgrade from 0.1.11-nirmata.1

Releases after `0.1.11-nirmata.1` drop the controller's `watchNamespace` and
`gateway.workspace` values, and the chart refuses to render with them.

1. Keep `workspace_managers` for `agents` in the gateway values, because the
   workspace already has objects, and add `workspace_provisioners` for new
   namespaces. Upgrade the gateway.
2. Label the namespace: `kubectl label namespace agents openshell.ai/workspace=agents`.
3. Upgrade the controller with the new values, not `--reuse-values`:

   ```shell
   helm upgrade openshell-controller \
     oci://ghcr.io/nirmata/openshell-kubernetes-controllers/charts/openshell-sandbox-controller \
     --version "$CONTROLLER_VERSION" --namespace openshell-controller --wait \
     --set gateway.url=https://openshell.openshell.svc:8080 \
     --set gateway.tls.secretName=gateway-tls \
     --set "secretsNamespaces={agents}"
   ```

## Declare a sandbox

A template supplies the image and environment, and a sandbox runs it. A
sandbox needs no credentials; to add them, see
[Give a sandbox credentials](#optional-give-a-sandbox-credentials).

```shell
kubectl apply -f - <<'EOF'
apiVersion: openshell.ai/v1alpha1
kind: OpenShellSandboxTemplate
metadata:
  name: demo-agent
  namespace: agents
spec:
  image: nvcr.io/nvidia/base/ubuntu:24.04
  environment:
    AGENT_RELEASE: "1"
---
apiVersion: openshell.ai/v1alpha1
kind: OpenShellSandbox
metadata:
  name: support-agent
  namespace: agents
spec:
  templateRef:
    name: demo-agent
EOF
kubectl -n agents wait --for=condition=Ready ossbxt/demo-agent --timeout=120s
kubectl -n agents wait --for=condition=Available ossbx/support-agent --timeout=400s
kubectl -n agents get ossbxt,ossbx
```

Run a command in the sandbox:

```shell
NAME=$(kubectl -n agents get ossbx support-agent -o jsonpath='{.status.sandboxName}')
openshell -g k8s sandbox exec "$NAME" --workspace agents --no-tty -- echo hello
```

## Optional: Give a sandbox credentials

Skip this section unless your agent calls an external service, such as
GitHub. A provider supplies the credentials without exposing them to the
agent. The token stays in a Kubernetes Secret, and no resource's spec or
status contains it. The controller sends it to the gateway, which stores it
and adds it to the sandbox's outbound requests to that service.

The gateway needs the GitHub provider profile before it accepts a `github`
provider, so import it first. Then create the Secret and the provider, and
attach the provider to the running sandbox.

`YOUR_TOKEN` is a placeholder, so these steps work without a GitHub account.
In a real deployment, replace it with a GitHub token, and create the Secret
from your secret manager instead of the command line:

```shell
curl -fsSLO "https://raw.githubusercontent.com/nirmata/openshell/v$VERSION/providers/github.yaml"
openshell -g k8s provider profile import -f github.yaml --workspace agents
kubectl -n agents create secret generic github-token --from-literal=token=YOUR_TOKEN
kubectl apply -f - <<'EOF'
apiVersion: openshell.ai/v1alpha1
kind: OpenShellProvider
metadata:
  name: github
  namespace: agents
spec:
  type: github
  credentials:
    - name: GITHUB_TOKEN
      secretKeyRef:
        name: github-token
        key: token
EOF
kubectl -n agents wait --for=condition=Ready osprov/github --timeout=120s
kubectl -n agents patch ossbx support-agent --type=merge -p '{"spec":{"providers":["github"]}}'
kubectl -n agents wait --for=jsonpath='{.status.applied.providers[0]}'=github ossbx/support-agent --timeout=120s
```

Check that the agent sees a placeholder instead of the token:

```shell
NAME=$(kubectl -n agents get ossbx support-agent -o jsonpath='{.status.sandboxName}')
openshell -g k8s sandbox exec "$NAME" --workspace agents --no-tty -- printenv GITHUB_TOKEN
```

The output is an opaque placeholder, not the value in the Secret. The
gateway replaces the placeholder with the real token only in requests that
`gh` or `git` send to `api.github.com` and `github.com`. This walkthrough's
image includes neither, so it never sends the token. To use it, build the
template's image with `gh` or `git` and a real token in the Secret.

To attach the provider when you create a sandbox, add `providers: [github]`
to its spec instead.

## Change a sandbox

You can change `policy`, `providers`, and `stopped` on a running sandbox. The
controller applies the change to the gateway and records it in
`status.applied`:

```shell
kubectl -n agents patch ossbx support-agent --type=merge -p '{"spec":{"stopped":true}}'
kubectl -n agents get ossbx support-agent -o jsonpath='{.status.gatewayPhase}{"\n"}'
kubectl -n agents patch ossbx support-agent --type=merge -p '{"spec":{"stopped":false}}'
```

`gatewayPhase` reports `Stopped`, then `Ready` again after you clear
`stopped`.

`templateRef`, `workload`, `command`, `restartPolicy`, and `serviceExposures`
can't change. To run a different workload, create a new sandbox. Changing a
template publishes a new revision: new sandboxes use it, and running sandboxes
keep the revision they started with.

## Deliver sandboxes with Argo CD

Argo CD syncs, diffs, and prunes these resources like any other. If you don't
run Argo CD yet, install it with
[Getting Started](https://argo-cd.readthedocs.io/en/stable/getting_started/).

Add a health check to ConfigMap `argocd-cm` in namespace `argocd`, so that
Argo CD waits for the controller:

```yaml
data:
  resource.customizations.health.openshell.ai_OpenShellSandbox: |
    hs = { status = "Progressing", message = "Waiting for the controller" }
    if obj.status ~= nil and obj.status.observedGeneration == obj.metadata.generation then
      for _, condition in ipairs(obj.status.conditions or {}) do
        if condition.type == "Available" then
          hs.message = condition.message
          if condition.status == "True" then
            hs.status = "Healthy"
          elseif obj.status.phase == "Blocked" or condition.reason == "CrashLooping"
              or condition.reason == "EndpointUnreachable" or condition.reason == "GatewayNotReady" then
            hs.status = "Degraded"
          end
        end
      end
    end
    return hs
```

Then point an Application with destination namespace `agents` at the Git path
or chart that holds your resources. This one syncs the sample template and
sandbox in
[nirmata/examples/argocd](https://github.com/nirmata/openshell/tree/nirmata/main/nirmata/examples/argocd);
replace `repoURL`, `targetRevision`, and `path` with your own:

```shell
kubectl apply -f - <<EOF
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: agents
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/nirmata/openshell
    targetRevision: v$VERSION
    path: nirmata/examples/argocd
  destination:
    server: https://kubernetes.default.svc
    namespace: agents
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
EOF
kubectl -n argocd get application agents
kubectl -n agents get ossbx argo-agent
```

The Application shows `Synced` and `Healthy` once sandbox `argo-agent` is
`Ready`. With `prune` and `selfHeal`:

- The Application is `Healthy` once every sandbox is `Ready`, and `Degraded`
  while one is blocked.
- An edit made outside Git makes the Application `OutOfSync`, and Argo CD
  restores the declared spec.
- Removing a sandbox from Git deletes it. Its finalizer holds the resource
  until the gateway sandbox is gone.

## Troubleshoot

Start with the resource's status and the controller log:

```shell
kubectl -n agents get ossbx support-agent -o jsonpath='{.status.phase} {.status.reason}{"\n"}'
kubectl -n openshell-controller logs deployment/openshell-controller-openshell-sandbox-controller
```

`Progressing` means the controller is retrying by itself. `Blocked` means you
need to act:

| Reason | What to do |
|---|---|
| `TemplateNotFound` | Create the template that `templateRef.name` names, in the sandbox's namespace. |
| `TemplateNamespaceNotAllowed` | Templates must be in the sandbox's namespace. Remove `templateRef.namespace`. |
| `ProviderNotFound` | Create the `OpenShellProvider`, or the gateway provider, that `providers` names. |
| `SecretNotFound` | Create the Secret and key that the provider's `secretKeyRef` names. |
| `PolicyInvalid` | Fix `spec.policy`; the gateway rejected it. |
| `UpdateRejected` | The gateway refused a change to `policy` or `providers`. Correct the spec. |
| `CreateRejected`, `PublishRejected`, `ProviderRejected` | Run `openshell -g k8s workspace get <workspace>` and check that `Managers` lists the controller's certificate CN. |
| `SecretsForbidden` | Create the Secrets RoleBinding in the namespace. See [Add a namespace](#add-a-namespace). |
| `WorkspaceConflict` | Another namespace, labeled earlier, uses this workspace. Change this namespace's `openshell.ai/workspace` label. |
| `WorkspaceUnavailable` | The controller can't create the workspace. Check the controller log and that `workspace_provisioners` lists its certificate CN. |
| `NamespaceNotEnabled` | The namespace lost its `openshell.ai/workspace` label. Label it again. |
| `NameCollision` | A gateway object with this name exists, and the controller didn't create it. Rename the resource. |
| `IdentityMismatch` | The gateway sandbox with this name was replaced outside the controller. Delete and recreate the resource. |

## Uninstall

Delete the resources first, so that the controller removes the gateway
objects:

```shell
kubectl delete namespace agents
helm uninstall openshell-controller -n openshell-controller
helm uninstall openshell -n openshell
openshell gateway remove k8s
```

Helm keeps the CRDs. Deleting them also deletes every remaining resource of
these kinds:

```shell
kubectl delete crd openshellsandboxes.openshell.ai \
  openshellsandboxtemplates.openshell.ai openshellproviders.openshell.ai
```
