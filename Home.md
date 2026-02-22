# talosctl-oidc Wiki

`talosctl-oidc` is an OIDC certificate exchange server for [Talos Linux](https://www.talos.dev/).
It validates OIDC ID tokens and issues ephemeral, short-lived client certificates signed by the Talos CA, enabling OIDC-based access control for `talosctl`.

> **Source:** [github.com/qjoly/talosctl-oidc](https://github.com/qjoly/talosctl-oidc)

---

## How It Works

1. The **server** (`talosctl-oidc serve`) runs alongside your cluster holding the Talos CA private key.
2. A **user** runs `talosctl-oidc login`, which opens a browser for OIDC authentication (Authorization Code + PKCE).
3. The client sends the resulting ID token to the server.
4. The server validates the token (signature, issuer, audience, expiry) and signs an **ephemeral short-lived client certificate** (default: 1 hour).
5. The client writes the certificate to `~/.talos/config`.
6. When the certificate expires, the user re-authenticates via OIDC.

---

## Deployment Methods

Choose the method that best fits your infrastructure:

| Method | Best for | Complexity |
|--------|----------|------------|
| [Talos System Extension](./Deployment-Talos-Extension) | Single-cluster, no existing Kubernetes infra | Low |
| [Kubernetes / Helm](./Deployment-Kubernetes) | Multi-cluster, existing Kubernetes platform | Medium |
| [Standalone systemd](./Deployment-Systemd) | Air-gapped, dedicated host, maximum simplicity | Low |

---

## Server Configuration Reference

All configuration for `talosctl-oidc serve` is done via **environment variables** — there are no CLI flags.

See the [Server Configuration](./Server-Configuration) page for the full reference:

- All environment variables and their defaults
- TLS modes (self-signed, provided cert, insecure)
- API endpoints (`/exchange`, `/healthz`, `/ca`, `/admin/*`)
- Audit logging

---

## Role-Based Access Control (RBAC)

RBAC lets you map OIDC claims (such as group membership) to different Talos roles, so users get only the permissions they need.

See the [RBAC](./RBAC) page for:

- How rule evaluation works
- Configuration reference and field descriptions
- Provider-specific examples (Authentik, Keycloak, Dex, Google)
- Debugging and troubleshooting

For a full breakdown of what each Talos role can and cannot do, see the [Talos Roles Reference](./Talos-Roles).

---

## Helm Chart — CA Provisioning Modes

When deploying via Kubernetes/Helm, there are three ways to provide the Talos CA to the pod:

| Mode | Description | Recommended for |
|------|-------------|-----------------|
| [A — Talos API Access from Kubernetes](./Method-A-Talos-API-Access-from-Kubernetes) | Talos provisions the CA secret directly into the pod | Production clusters on Talos 1.3+ |
| [B — Manual Secret](./Method-B-Manual-Secret) | You create the Kubernetes Secret from extracted CA files | Environments where you control the secret lifecycle |
| [C — Inline Values](./Method-C-Inline-Values) | CA PEM contents are pasted directly into `values.yaml` | Quick local tests / evaluation only |

---

## Common Prerequisites

- **Go 1.25+** (to build from source)
- **A running Talos cluster** with API access
- **The Talos API CA certificate and private key** (from `controlplane.yaml` under `machine.ca`)
- **An OIDC provider** with a configured public client (Dex, Keycloak, Authentik, Google, etc.)

### OIDC Provider Settings

| Setting | Value |
|---------|-------|
| Client type | Public |
| Grant type | Authorization Code |
| Redirect URI | `http://127.0.0.1:8900/callback` |
| Scopes | `openid`, `profile`, `email` |
| PKCE | Enabled (S256) |

### Extracting the Talos CA

```bash
# From controlplane.yaml
yq '.machine.ca.crt' controlplane.yaml | base64 -d > talos-ca.crt
yq '.machine.ca.key' controlplane.yaml | base64 -d > talos-ca.key
```

> Use the **machine/API CA** (`machine.ca` in `controlplane.yaml`), not the OS-level CA from `secrets.yaml`.

---

## Client Usage

After running `talosctl-oidc login`, use `talosctl` normally:

```bash
talosctl --context oidc version
talosctl --context oidc get members
talosctl --context oidc dashboard
```

### Multiple Clusters

Use `--context-name` to keep credentials for different clusters separate:

```bash
talosctl-oidc login \
  --provider https://idp.example.com/... \
  --client-id talosctl \
  --server https://prod-server:8443 \
  --server-ca prod-ca.pem \
  --context-name prod

talosctl-oidc login \
  --provider https://idp.example.com/... \
  --client-id talosctl \
  --server https://staging-server:8443 \
  --server-ca staging-ca.pem \
  --context-name staging
```
