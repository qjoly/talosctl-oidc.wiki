# Method A — Talos API Access from Kubernetes

> **Use this method on Talos 1.3+ when you want Talos itself to manage the CA secret lifecycle.**

Talos has a built-in feature called [Kubernetes Talos API Access](https://docs.siderolabs.com/kubernetes-guides/advanced-guides/talos-api-access-from-k8s/) that lets Kubernetes workloads request Talos API credentials via a custom `talos.dev/v1alpha1 ServiceAccount`. When you enable this in the chart, Talos provisions a Kubernetes Secret containing the OS CA certificate and key, and mounts it directly into the pod.

No manual secret creation is required.

---

## How it works

1. You enable `kubernetesTalosAPIAccess` in your Talos machine config.
2. The chart creates a `talos.dev/v1alpha1 ServiceAccount` named `<release>-talosctl-oidc-talos-secrets`.
3. Talos detects the ServiceAccount and provisions a Kubernetes Secret with the same name (`<release>-talosctl-oidc-talos-secrets`) containing:
   - `os.crt` — the Talos OS CA certificate
   - `os.key` — the Talos OS CA private key
4. The chart mounts that Secret into the pod at `/var/run/secrets/talos.dev/`.
5. The pod is given `tolerations: [{operator: Exists}]` so it can be scheduled on control-plane nodes (which carry the `node-role.kubernetes.io/control-plane` taint in Talos).

The server is configured with:
- `TALOSCTL_OIDC_CA_CERT=/var/run/secrets/talos.dev/os.crt`
- `TALOSCTL_OIDC_CA_KEY=/var/run/secrets/talos.dev/os.key`

---

## Step 1 — Enable kubernetesTalosAPIAccess in your machine config

Apply a patch to each control-plane node's machine config. The `allowedKubernetesNamespaces` must include the namespace where you will install the chart.

```yaml
# talos-api-access-patch.yaml
machine:
  features:
    kubernetesTalosAPIAccess:
      enabled: true
      allowedRoles:
        - os:admin
      allowedKubernetesNamespaces:
        - talosctl-oidc
```

```bash
talosctl apply-config --patch @talos-api-access-patch.yaml
```

> This must be applied to **all control-plane nodes** (or to the machine config that is shared by all control-plane nodes).

---

## Step 2 — Prepare your `values.yaml`

```yaml
# values.yaml

talos:
  apiAccess:
    enabled: true
    roles:
      - "os:admin"   # must match allowedRoles in the machine config above

config:
  issuerUrl: "https://your-oidc-provider.example.com"
  clientId: "talosctl"
  endpoints:
    - "192.168.1.10"
    - "192.168.1.11"
  roles:
    - "os:admin"
  certTTL: "1h"
  adminToken: "changeme"   # Optional: enables /admin/* endpoints
```

When `talos.apiAccess.enabled: true`, the `caSecretName`, `caCert`, and `caKey` fields are ignored.

---

## Step 3 — Install the chart

```bash
helm install talosctl-oidc ./charts/talosctl-oidc \
  --namespace talosctl-oidc \
  --create-namespace \
  -f values.yaml
```

---

## Step 4 — Verify

After a few seconds, Talos should provision the secret:

```bash
kubectl get secret -n talosctl-oidc
# You should see: <release>-talosctl-oidc-talos-secrets

kubectl -n talosctl-oidc get pods
# Pod should be Running

kubectl -n talosctl-oidc logs deploy/talosctl-oidc
# Should show: "Loaded Talos CA from /var/run/secrets/talos.dev/os.crt"
```

Health check:

```bash
# Get the service address
kubectl -n talosctl-oidc get svc

curl -k https://<service-ip>:8443/healthz
# -> 200 ok
```

---

## Toleration behavior

When `talos.apiAccess.enabled: true`, the chart replaces your `tolerations` list with a single catch-all toleration:

```yaml
tolerations:
  - operator: Exists
```

This is required so the pod can be scheduled on Talos control-plane nodes (which are tainted with `node-role.kubernetes.io/control-plane:NoSchedule`). Your own `tolerations` values from `values.yaml` are **not merged** when API access is enabled.

---

## Exposing the service

By default the service is `ClusterIP`. To make it reachable from developer workstations, change the service type:

**LoadBalancer:**

```yaml
service:
  type: LoadBalancer
  port: 8443
```

**NodePort:**

```yaml
service:
  type: NodePort
  port: 8443
```

**Ingress with TLS passthrough** (nginx example — requires `ssl-passthrough` enabled on the controller):

```yaml
ingress:
  enabled: true
  className: "nginx"
  annotations:
    nginx.ingress.kubernetes.io/ssl-passthrough: "true"
  hosts:
    - host: talosctl-oidc.example.com
      paths:
        - path: /
          pathType: Prefix
```

---

[← Back to Home](./Home) | [Kubernetes Deployment Overview](./Deployment-Kubernetes)
