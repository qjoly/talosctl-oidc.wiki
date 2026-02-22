# Server Configuration Reference

All configuration for `talosctl-oidc serve` is done via **environment variables**. There are no CLI flags.

---

## Environment Variables

### Required

| Variable | Description |
|----------|-------------|
| `TALOSCTL_OIDC_CA_CERT` | Path to the Talos CA certificate file (PEM) |
| `TALOSCTL_OIDC_CA_KEY` | Path to the Talos CA private key file (PEM) |
| `TALOSCTL_OIDC_ISSUER_URL` | OIDC provider issuer URL (used for OIDC discovery and token validation) |
| `TALOSCTL_OIDC_CLIENT_ID` | Expected OIDC client ID; also used as the token audience |
| `TALOSCTL_OIDC_ENDPOINTS` | Comma-separated list of Talos node endpoints (IPs or hostnames) returned to clients |

### Optional — General

| Variable | Default | Description |
|----------|---------|-------------|
| `TALOSCTL_OIDC_LISTEN` | `:8443` | TCP address to listen on (e.g. `0.0.0.0:8443`, `:9090`) |
| `TALOSCTL_OIDC_CERT_TTL` | `1h` | Lifetime of issued client certificates. Accepts Go duration strings (e.g. `30m`, `2h`, `24h`) |
| `TALOSCTL_OIDC_ROLES` | `os:admin` | Comma-separated list of Talos roles to embed in issued certificates. Used as fallback when RBAC is enabled but no rule matches. Set to empty to deny access when no RBAC rule matches |
| `TALOSCTL_OIDC_CLIENT_SECRET` | — | OIDC client secret. Required only when the OIDC provider issues HS256-signed tokens |

### Optional — TLS

The three TLS modes are mutually exclusive. Precedence order:

1. `TALOSCTL_OIDC_TLS_CERT` + `TALOSCTL_OIDC_TLS_KEY` (highest — provided certificate)
2. `TALOSCTL_OIDC_INSECURE=true` (plain HTTP)
3. Default: auto-generated self-signed certificate

| Variable | Default | Description |
|----------|---------|-------------|
| `TALOSCTL_OIDC_TLS_CERT` | — | Path to a TLS certificate file. Must be set together with `TALOSCTL_OIDC_TLS_KEY` |
| `TALOSCTL_OIDC_TLS_KEY` | — | Path to a TLS private key file. Must be set together with `TALOSCTL_OIDC_TLS_CERT` |
| `TALOSCTL_OIDC_INSECURE` | `false` | Set to `true` or `1` to serve plain HTTP. Logs a startup warning |
| `TALOSCTL_OIDC_DATA_DIR` | — | Directory for persisting the self-signed TLS certificate across restarts (see below) |

### Optional — Admin & Audit

| Variable | Default | Description |
|----------|---------|-------------|
| `TALOSCTL_OIDC_ADMIN_TOKEN` | — | Bearer token that protects the `/admin/*` endpoints. When unset, the admin API is disabled |
| `TALOSCTL_OIDC_AUDIT_LOG` | stdout | Path to the audit log file. Use `-` for stdout |

---

## TLS Mode Details

### Mode 1 — Auto-generated self-signed certificate (default)

When neither `TALOSCTL_OIDC_TLS_CERT` nor `TALOSCTL_OIDC_INSECURE` is set, the server:

1. Generates an ECDSA P-256 self-signed CA.
2. Issues a server certificate signed by that CA (valid for 10 years).
3. Logs the CA fingerprint and PEM at startup so you can distribute it to clients.

The CA PEM is also available via the `/ca` endpoint (see below).

**Persisting the self-signed CA across restarts:**

Set `TALOSCTL_OIDC_DATA_DIR` to a writable directory. The server stores four files there:

```
<DATA_DIR>/ca.crt      — CA certificate PEM
<DATA_DIR>/ca.key      — CA private key PEM
<DATA_DIR>/server.crt  — Server certificate PEM
<DATA_DIR>/server.key  — Server private key PEM
```

On restart, if all four files exist, they are reloaded instead of generating new ones. This keeps the CA stable so clients don't need to re-trust it after a restart.

If the directory is not writable, the server falls back to in-memory generation and logs a warning. The CA will change on every restart.

### Mode 2 — Provided TLS certificate

```bash
TALOSCTL_OIDC_TLS_CERT=/path/to/server.crt
TALOSCTL_OIDC_TLS_KEY=/path/to/server.key
```

Both variables must be set together. Setting only one is an error. The `/ca` endpoint returns 404 in this mode.

### Mode 3 — Plain HTTP (insecure)

```bash
TALOSCTL_OIDC_INSECURE=true
```

A startup warning is logged. Only use this when TLS is terminated upstream (reverse proxy, ingress controller). Setting `TALOSCTL_OIDC_INSECURE=true` together with `TALOSCTL_OIDC_TLS_CERT` is an error.

---

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/exchange` | Main endpoint. Accepts `{"id_token": "..."}`, returns an ephemeral client certificate |
| `GET` | `/healthz` | Health check. Returns `200 ok` |
| `GET` | `/ca` | Returns the self-signed CA PEM. Only available in self-signed TLS mode; returns 404 otherwise |
| `GET` | `/admin/stats` | Server statistics (requires `Authorization: Bearer <ADMIN_TOKEN>`) |
| `GET` | `/admin/certs` | List of currently active issued certificates (requires `Authorization: Bearer <ADMIN_TOKEN>`) |

### POST /exchange

**Request:**

```json
{"id_token": "eyJ..."}
```

**Response (200):**

```json
{
  "ca":        "-----BEGIN CERTIFICATE-----\n...",
  "cert":      "-----BEGIN CERTIFICATE-----\n...",
  "key":       "-----BEGIN EC PRIVATE KEY-----\n...",
  "endpoints": ["192.168.1.10", "192.168.1.11"],
  "ttl_seconds": 3600
}
```

**Error response:**

```json
{"error": "invalid token: ..."}
```

The server validates: token signature (via provider JWKS), issuer, audience (client ID), and expiry. On success it signs an ephemeral ECDSA client certificate with the configured Talos roles.

### GET /admin/stats

```bash
curl -H "Authorization: Bearer <ADMIN_TOKEN>" https://server:8443/admin/stats
```

### GET /admin/certs

```bash
curl -H "Authorization: Bearer <ADMIN_TOKEN>" https://server:8443/admin/certs
```

Returns a JSON array of currently active (non-expired) issued certificates with subject, email, issued_at, and expiry fields.

---

## Audit Logging

When `TALOSCTL_OIDC_AUDIT_LOG` is set (or defaulting to stdout), the server emits structured JSON audit events for:

- Authentication failures (`auth_failure`)
- Successful authentications (`auth_success`)
- Certificate issuances (`cert_issued`)
- Certificate generation errors (`cert_error`)

Each event includes the client IP, OIDC subject, email, issuer, and (for cert events) the roles and TTL.

---

## RBAC — Dynamic Role Mapping

By default, all authenticated users receive the same static `TALOSCTL_OIDC_ROLES`. RBAC lets you map OIDC claims (e.g. group membership) to different Talos roles dynamically.

RBAC is configured exclusively via the **config file** (`rbac.rules`). There is no environment variable equivalent.

```yaml
# Fallback roles. Set to [] to deny when no rule matches.
roles: []

rbac:
  rules:
    - claim: groups
      value: platform-admins
      roles:
        - os:admin
    - claim: groups
      value: developers
      roles:
        - os:reader
```

See the [RBAC](./RBAC) page for the full reference, provider-specific examples, and debugging guidance.

---

## Validation Rules

The server refuses to start if:

- Any required variable is missing
- `TALOSCTL_OIDC_CERT_TTL` is not a valid Go duration string
- `TALOSCTL_OIDC_TLS_CERT` is set without `TALOSCTL_OIDC_TLS_KEY` (or vice versa)
- Both `TALOSCTL_OIDC_TLS_CERT` and `TALOSCTL_OIDC_INSECURE=true` are set

---

[← Back to Home](./Home)
