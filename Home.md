# talosctl-oidc — Helm Chart Deployment

Welcome to the **talosctl-oidc** wiki.

`talosctl-oidc` is an OIDC certificate exchange server for [Talos Linux](https://www.talos.dev/).
It validates OIDC ID tokens and issues ephemeral, short-lived client certificates signed by the Talos OS CA, enabling OIDC-based access control for `talosctl`.

---

## Helm Chart — Choosing a Deployment Method

The chart needs access to the **Talos OS CA certificate and private key** so it can sign ephemeral client certificates.
There are three ways to provide it — pick the one that best fits your environment:

| Method | Description | Recommended for |
|--------|-------------|-----------------|
| [A — Talos API Access from Kubernetes](./Method-A-Talos-API-Access-from-Kubernetes) | Talos provisions the CA secret directly into the pod. No manual secret management. | Production clusters running Talos 1.3+ |
| [B — Manual Secret](./Method-B-Manual-Secret) | You extract the CA from your Talos config files and create a Kubernetes Secret yourself. | Environments where you control secret lifecycle |
| [C — Inline Values](./Method-C-Inline-Values) | CA PEM contents are passed directly in `values.yaml`. Simple but not GitOps-safe. | Quick local tests / evaluation |

---

## Common Prerequisites

- Helm 3
- A Kubernetes cluster running Talos Linux
- An OIDC provider (Dex, Keycloak, Google, GitHub, etc.)

## Quick Install (all methods)

```bash
helm install talosctl-oidc ./charts/talosctl-oidc \
  --namespace talos-system \
  --create-namespace \
  -f my-values.yaml
```

Refer to each method's page for the required `values.yaml` content.
