# Method A — Talos API Access from Kubernetes

> **Recommended for production clusters running Talos 1.3+.**

This method uses the native [Talos API Access from Kubernetes](https://docs.siderolabs.com/kubernetes-guides/advanced-guides/talos-api-access-from-k8s/) feature.
Talos automatically provisions the OS CA certificate and private key directly into the pod as a Kubernetes Secret — you never have to extract, store, or rotate the CA key yourself.

---

## How it works

1. You enable the `kubernetesTalosAPIAccess` feature in the Talos machine config.
2. The Helm chart creates a `talos.dev/v1alpha1` `ServiceAccount` resource.
3. Talos detects the `ServiceAccount` and provisions a Kubernetes `Secret` in the same namespace containing `os.crt` and `os.key`.
4. The chart mounts that secret into the pod at `/var/run/secrets/talos.dev`.
5. `talosctl-oidc` reads the CA from those files and uses it to sign ephemeral client certificates.

No Kubernetes Secret containing the CA key needs to be created or managed manually.

---

## Step 1 — Enable the feature in the Talos machine config

Edit the machine config on each control-plane node:

```bash
talosctl -n <control-plane-ip> edit machineconfig
```

Add (or merge) the following under `machine.features`:

```yaml
machine:
  features:
    kubernetesTalosAPIAccess:
      enabled: true
      allowedRoles:
        - os:admin          # must include every role talosctl-oidc will request
      allowedKubernetesNamespaces:
        - talos-system      # namespace where the chart is deployed
```

> **Important:** The `allowedRoles` list must cover the roles you configure in `talos.apiAccess.roles` in the chart values. If a role is requested but not allowed here, Talos will refuse to provision the secret.

Apply and reboot if necessary:

```bash
talosctl -n <control-plane-ip> apply-config --file controlplane.yaml
```

---

## Step 2 — Prepare your `values.yaml`

```yaml
# values.yaml

talos:
  apiAccess:
    enabled: true
    roles:
      - os:admin        # must match allowedRoles in machine config

config:
  issuerUrl: "https://your-oidc-provider.example.com"
  clientId: "talosctl-oidc"
  endpoints:
    - "192.168.1.10"   # Talos control-plane node IPs
    - "192.168.1.11"
  roles:
    - "os:admin"
  certTTL: "1h"

  # OIDC client secret — use an existing secret (recommended)
  existingSecret: "talosctl-oidc-config"
  # or inline:
  # clientSecret: "my-client-secret"
```

---

## Step 3 — Create the OIDC client secret (if needed)

If your OIDC provider requires a client secret:

```bash
kubectl create secret generic talosctl-oidc-config \
  --from-literal=client-secret="your-oidc-client-secret" \
  --namespace talos-system
```

---

## Step 4 — Install the chart

```bash
helm install talosctl-oidc ./charts/talosctl-oidc \
  --namespace talos-system \
  --create-namespace \
  -f values.yaml
```

---

## What the chart creates

With `talos.apiAccess.enabled: true`, the chart renders:

- A `talos.dev/v1alpha1` `ServiceAccount` named `<release>-talos-secrets`.
- A `Deployment` that:
  - Sets `TALOSCTL_OIDC_CA_CERT=/var/run/secrets/talos.dev/os.crt`
  - Sets `TALOSCTL_OIDC_CA_KEY=/var/run/secrets/talos.dev/os.key`
  - Mounts the Talos-provisioned secret at `/var/run/secrets/talos.dev`
  - Adds `tolerations: [{operator: Exists}]` so the pod can be scheduled on control-plane nodes

> `nodeSelector` and `affinity` from `values.yaml` are ignored in this mode because the pod must be able to reach the Talos API, which is only available on control-plane nodes.

---

## Troubleshooting

**Pod stays in `Pending` because the secret doesn't exist yet**

Talos provisions the secret asynchronously after detecting the `ServiceAccount`. Wait a few seconds and check:

```bash
kubectl get secret <release>-talosctl-oidc-talos-secrets -n talos-system
```

**Secret exists but pod fails with "loading CA: ..."**

Verify the files inside the secret have the expected keys:

```bash
kubectl get secret <release>-talosctl-oidc-talos-secrets -n talos-system -o jsonpath='{.data}' | jq 'keys'
# expected: ["os.crt", "os.key"]
```

**Talos doesn't provision the secret**

- Confirm `kubernetesTalosAPIAccess.enabled: true` in the machine config.
- Confirm the chart's namespace is listed under `allowedKubernetesNamespaces`.
- Confirm the requested roles are listed under `allowedRoles`.

---

[← Back to Home](./Home)
