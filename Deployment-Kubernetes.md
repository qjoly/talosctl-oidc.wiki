# Deployment — Helm Chart

The Helm chart deploys `talosctl-oidc` as a Kubernetes workload. It is the recommended approach when you already have a Kubernetes cluster running on top of Talos.

> **Chart location:** `charts/talosctl-oidc/` in the repository

---

## Prerequisites

- Kubernetes cluster (running on Talos, or any other distribution)
- Helm 3
- The Talos CA certificate and private key (`ca.crt` / `ca.key`)

---

## Installation

```bash
helm install talosctl-oidc ./charts/talosctl-oidc \
  --namespace talosctl-oidc \
  --create-namespace \
  -f my-values.yaml
```

---

## CA Provisioning — Three Sub-modes

The chart supports three mutually exclusive ways to provide the Talos CA to the pod. Pick **one**.

### Sub-mode A — Talos API Access from Kubernetes

Talos itself injects the CA into the pod via a projected volume. No secret management needed.

**Requirements:**
- `kubernetesTalosAPIAccess` must be enabled in the Talos machine config
- The allowed roles must include `os:admin` (or whatever roles you configure)

**values.yaml:**

```yaml
talos:
  apiAccess:
    enabled: true
    roles:
      - "os:admin"
```

When enabled, the chart creates a `talos.dev/v1alpha1` `ServiceAccount`. Talos provisions the CA at:
- `/var/run/secrets/talos.dev/os.crt`
- `/var/run/secrets/talos.dev/os.key`

The pod also gets `tolerations: [{operator: Exists}]` added automatically so it can be scheduled on Talos control-plane nodes.

> When `apiAccess.enabled: true`, the `caSecretName`, `caCert`, and `caKey` fields are ignored.

---

### Sub-mode B — Existing Secret

Reference a Kubernetes secret you created manually.

**Create the secret:**

```bash
kubectl create secret generic talos-ca \
  --from-file=talos-ca.crt=/path/to/ca.crt \
  --from-file=talos-ca.key=/path/to/ca.key \
  --namespace talosctl-oidc
```

**values.yaml:**

```yaml
talos:
  caSecretName: "talos-ca"
  caSecretKeys:
    cert: "talos-ca.crt"   # default
    key: "talos-ca.key"    # default
```

---

### Sub-mode C — Inline CA (chart creates the secret)

Pass the CA contents directly in `values.yaml`. The chart creates the secret for you.

> Not recommended for production GitOps repositories — the CA key will be stored in plain text in your values file.

**values.yaml:**

```yaml
talos:
  caCert: |
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
  caKey: |
    -----BEGIN EC PRIVATE KEY-----
    ...
    -----END EC PRIVATE KEY-----
```

---

## OIDC & Application Configuration

```yaml
config:
  issuerUrl: "https://accounts.example.com"   # Required
  clientId: "talosctl"                         # Required
  endpoints:                                   # Required — Talos node IPs or hostnames
    - "192.168.1.10"
    - "192.168.1.11"

  clientSecret: ""          # Optional — for HS256-signed tokens
  adminToken: ""            # Optional — enables /admin/* endpoints
  roles:
    - "os:admin"            # Default
  certTTL: "1h"             # Default
  auditLog: "-"             # Default: stdout
  insecure: false           # Set true if terminating TLS at ingress
```

**Using an existing secret for `clientSecret` / `adminToken`:**

```bash
kubectl create secret generic oidc-secrets \
  --from-literal=client-secret=<value> \
  --from-literal=admin-token=<value> \
  --namespace talosctl-oidc
```

```yaml
config:
  existingSecret: "oidc-secrets"
```

The chart expects keys `client-secret` and `admin-token` inside the secret.

---

## TLS / Ingress

By default the service is `ClusterIP` on port `8443` with HTTPS (self-signed cert generated at startup).

**With an ingress (TLS terminated at the ingress controller):**

```yaml
config:
  insecure: true   # Pod serves plain HTTP; TLS is handled by the ingress

ingress:
  enabled: true
  className: "nginx"
  annotations:
    nginx.ingress.kubernetes.io/backend-protocol: "HTTP"
  hosts:
    - host: talosctl-oidc.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: talosctl-oidc-tls
      hosts:
        - talosctl-oidc.example.com
```

**With provided TLS certificates (no ingress):**

Create a secret with your cert and key, then pass the paths via environment variables using `extraEnv` (or mount the secret and point `TALOSCTL_OIDC_TLS_CERT` / `TALOSCTL_OIDC_TLS_KEY` at it).

---

## Service

```yaml
service:
  type: ClusterIP   # Change to LoadBalancer or NodePort to expose externally
  port: 8443
  targetPort: 8443
```

---

## Full Minimal Example

```yaml
# values.yaml
talos:
  apiAccess:
    enabled: true
    roles:
      - "os:admin"

config:
  issuerUrl: "https://accounts.example.com"
  clientId: "talosctl"
  endpoints:
    - "192.168.1.10"
    - "192.168.1.11"
  adminToken: "changeme"

service:
  type: LoadBalancer
  port: 8443
```

```bash
helm install talosctl-oidc ./charts/talosctl-oidc \
  --namespace talosctl-oidc \
  --create-namespace \
  -f values.yaml
```

---

## Verifying the Deployment

```bash
kubectl -n talosctl-oidc get pods
kubectl -n talosctl-oidc logs deploy/talosctl-oidc
```

Health check:

```bash
curl -k https://<service-ip>:8443/healthz
# -> 200 ok
```

---

[← Back to Home](./Home)
