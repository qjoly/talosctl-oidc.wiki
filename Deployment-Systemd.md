# Deployment — Standalone Server

Run `talosctl-oidc` directly on any Linux host as a `systemd` service. No Kubernetes or Talos extension infrastructure is required.

> **Best for:** Multi-cluster setups, air-gapped environments, or when you want to keep the OIDC server completely separate from your Talos nodes.

---

## Prerequisites

- A Linux host (VM or bare-metal) reachable by your users and by your Talos nodes
- The `talosctl-oidc` binary (download from [GitHub Releases](https://github.com/qjoly/talosctl-oidc/releases) or build from source)
- The Talos CA certificate and private key (`ca.crt` / `ca.key`)

---

## Install the Binary

**From releases:**

```bash
curl -Lo /usr/local/bin/talosctl-oidc \
  https://github.com/qjoly/talosctl-oidc/releases/latest/download/talosctl-oidc-linux-amd64
chmod +x /usr/local/bin/talosctl-oidc
```

**From source:**

```bash
git clone https://github.com/qjoly/talosctl-oidc.git
cd talosctl-oidc
go build -o /usr/local/bin/talosctl-oidc .
```

---

## Place the Talos CA Files

```bash
mkdir -p /etc/talosctl-oidc
cp /path/to/ca.crt /etc/talosctl-oidc/ca.crt
cp /path/to/ca.key /etc/talosctl-oidc/ca.key
chmod 600 /etc/talosctl-oidc/ca.key
```

---

## Create the Environment File

All configuration is done via environment variables. Create `/etc/talosctl-oidc/env`:

```bash
# /etc/talosctl-oidc/env

# Required
TALOSCTL_OIDC_CA_CERT=/etc/talosctl-oidc/ca.crt
TALOSCTL_OIDC_CA_KEY=/etc/talosctl-oidc/ca.key
TALOSCTL_OIDC_ISSUER_URL=https://accounts.example.com
TALOSCTL_OIDC_CLIENT_ID=talosctl
TALOSCTL_OIDC_ENDPOINTS=192.168.1.10,192.168.1.11

# Optional
TALOSCTL_OIDC_LISTEN=:8443
TALOSCTL_OIDC_CERT_TTL=1h
TALOSCTL_OIDC_ROLES=os:admin
TALOSCTL_OIDC_CLIENT_SECRET=
TALOSCTL_OIDC_ADMIN_TOKEN=changeme

# TLS (choose one mode — see below)
TALOSCTL_OIDC_DATA_DIR=/var/lib/talosctl-oidc

# Audit log (default: stdout)
TALOSCTL_OIDC_AUDIT_LOG=-
```

```bash
chmod 600 /etc/talosctl-oidc/env
```

---

## TLS Modes

Choose **one** of the following:

### Mode 1 — Auto-generated self-signed certificate (default)

No TLS variables needed. The server generates a self-signed ECDSA P-256 certificate at startup and logs the CA PEM to stdout. Set `TALOSCTL_OIDC_DATA_DIR` to persist the certificate across restarts so the CA stays stable:

```bash
TALOSCTL_OIDC_DATA_DIR=/var/lib/talosctl-oidc
```

The CA PEM is also available at the `/ca` endpoint:

```bash
curl http://localhost:8443/ca   # Only available in self-signed mode
```

### Mode 2 — Provided TLS certificate

```bash
TALOSCTL_OIDC_TLS_CERT=/etc/talosctl-oidc/server.crt
TALOSCTL_OIDC_TLS_KEY=/etc/talosctl-oidc/server.key
```

### Mode 3 — Plain HTTP (insecure)

```bash
TALOSCTL_OIDC_INSECURE=true
```

> Only use this if TLS is terminated upstream (e.g. by a reverse proxy).

---

## Create the systemd Service

Create `/etc/systemd/system/talosctl-oidc.service`:

```ini
[Unit]
Description=talosctl-oidc OIDC certificate exchange server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
EnvironmentFile=/etc/talosctl-oidc/env
ExecStart=/usr/local/bin/talosctl-oidc serve
Restart=on-failure
RestartSec=5s

# Harden the service
DynamicUser=yes
StateDirectory=talosctl-oidc
ReadOnlyPaths=/etc/talosctl-oidc

[Install]
WantedBy=multi-user.target
```

> If you use `DynamicUser=yes`, set `TALOSCTL_OIDC_DATA_DIR=/var/lib/talosctl-oidc` so the service can write its persistent TLS cert there (systemd creates this directory automatically when `StateDirectory` is set).

Enable and start:

```bash
systemctl daemon-reload
systemctl enable --now talosctl-oidc
```

---

## Verify

```bash
# Service status
systemctl status talosctl-oidc

# Logs
journalctl -u talosctl-oidc -f

# Health check
curl -k https://localhost:8443/healthz
# -> 200 ok
```

---

## All Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `TALOSCTL_OIDC_CA_CERT` | Yes | — | Path to the Talos CA certificate |
| `TALOSCTL_OIDC_CA_KEY` | Yes | — | Path to the Talos CA private key |
| `TALOSCTL_OIDC_ISSUER_URL` | Yes | — | OIDC issuer URL |
| `TALOSCTL_OIDC_CLIENT_ID` | Yes | — | Expected OIDC client ID / audience |
| `TALOSCTL_OIDC_ENDPOINTS` | Yes | — | Talos node endpoints, comma-separated |
| `TALOSCTL_OIDC_LISTEN` | No | `:8443` | Address to listen on |
| `TALOSCTL_OIDC_CERT_TTL` | No | `1h` | Lifetime of issued client certificates |
| `TALOSCTL_OIDC_ROLES` | No | `os:admin` | Talos roles, comma-separated |
| `TALOSCTL_OIDC_CLIENT_SECRET` | No | — | OIDC client secret (for HS256 tokens) |
| `TALOSCTL_OIDC_ADMIN_TOKEN` | No | — | Bearer token to enable `/admin/*` API |
| `TALOSCTL_OIDC_AUDIT_LOG` | No | stdout | Path to audit log file (`-` = stdout) |
| `TALOSCTL_OIDC_DATA_DIR` | No | — | Directory to persist the self-signed TLS cert |
| `TALOSCTL_OIDC_TLS_CERT` | No | — | Path to TLS certificate file |
| `TALOSCTL_OIDC_TLS_KEY` | No | — | Path to TLS private key file |
| `TALOSCTL_OIDC_INSECURE` | No | `false` | Serve plain HTTP instead of HTTPS |

---

[← Back to Home](./Home)
