# Method C — Inline Values

> **Use this method for quick local tests and evaluation only.**
> The Talos OS CA private key will be stored in plaintext inside `values.yaml`. Do not use this method in production or commit the values file to version control.

With this method, you paste the CA certificate and key directly into `values.yaml`. The chart creates the Kubernetes `Secret` for you.

---

## How it works

1. You encode the Talos CA cert and key as base64 strings.
2. You put them in `values.yaml` under `talos.caCert` and `talos.caKey`.
3. The chart renders a Kubernetes `Secret` named `<release>-talosctl-oidc-ca` from those values and mounts it into the pod at `/etc/talos/`.

---

## Step 1 — Encode the CA cert and key

### From `secrets.yaml`

```bash
# Decode stored base64 value, then re-encode for values.yaml
yq '.secrets.certs.os.crt' secrets.yaml | base64 -d | base64
yq '.secrets.certs.os.key' secrets.yaml | base64 -d | base64
```

### From raw PEM files

```bash
base64 < talos-ca.crt
base64 < talos-ca.key
```

---

## Step 2 — Prepare your `values.yaml`

Paste the output of the commands above into `values.yaml`:

```yaml
# values.yaml

talos:
  caCert: "LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0t..."   # base64-encoded PEM
  caKey:  "LS0tLS1CRUdJTiBFQzIgUFJJVkFURSBLRVkt..."   # base64-encoded PEM
  # caSecretKeys defaults (used as the Secret key names):
  #   cert: "talos-ca.crt"
  #   key:  "talos-ca.key"

config:
  issuerUrl: "https://your-oidc-provider.example.com"
  clientId: "talosctl-oidc"
  endpoints:
    - "192.168.1.10"
  roles:
    - "os:admin"
  certTTL: "1h"

  # Optional OIDC client secret (also inline — same caveats apply)
  clientSecret: "my-client-secret"
```

> **Warning:** Anyone with access to this `values.yaml` file or the resulting Kubernetes `Secret` can sign arbitrary Talos client certificates. Treat the CA key with the same care as a root CA private key.

---

## Step 3 — Install the chart

```bash
helm install talosctl-oidc ./charts/talosctl-oidc \
  --namespace talos-system \
  --create-namespace \
  -f values.yaml
```

The chart creates:
- A `Secret` named `<release>-talosctl-oidc-ca` with the CA cert and key.
- A `Secret` named `<release>-talosctl-oidc-config` with the client secret (if set).

Both are mounted into the pod automatically.

---

## Upgrading

When you run `helm upgrade`, the secrets are re-rendered from the values. To rotate the CA:

```bash
# Update talos.caCert and talos.caKey in values.yaml, then:
helm upgrade talosctl-oidc ./charts/talosctl-oidc -f values.yaml
kubectl rollout restart deployment/talosctl-oidc -n talos-system
```

---

## When to move to a better method

Once you move beyond evaluation:

- Use [Method B](./Method-B-Manual-Secret) to keep the CA key in a Kubernetes Secret that you control without embedding it in Helm values.
- Use [Method A](./Method-A-Talos-API-Access-from-Kubernetes) on Talos 1.3+ to have Talos manage the secret entirely.

---

[← Back to Home](./Home) | [Kubernetes Deployment Overview](./Deployment-Kubernetes)
