# Configuration

The `serve` command supports configuration via both a YAML configuration file and environment variables. This allows for flexible deployment strategies, such as defining base settings in a file (e.g., via a ConfigMap) and overriding specific values (like secrets) with environment variables.

## Precedence

When both a configuration file and environment variables are used, **environment variables take precedence**.

1. **Environment Variables** (Highest priority)
2. **Configuration File** (Base values)
3. **Defaults** (Lowest priority)

This follows the standard 12-factor app pattern, allowing you to override any file-based setting at runtime without modifying the file.

## Configuration File

You can specify a configuration file using the `--config` flag or the `TALOSCTL_OIDC_CONFIG` environment variable.

```bash
# Using the flag
talosctl-oidc serve --config /etc/talosctl-oidc/config.yaml

# Using the environment variable
export TALOSCTL_OIDC_CONFIG=/etc/talosctl-oidc/config.yaml
talosctl-oidc serve
```

### Example `config.yaml`

```yaml
# OIDC Provider Configuration
issuer_url: https://accounts.google.com
client_id: my-client-id
client_secret: my-client-secret  # Optional (for confidential clients)

# Talos Configuration
# You can provide the CA via file paths OR inline data
ca_cert: /etc/talosctl-oidc/ca.crt
ca_key: /etc/talosctl-oidc/ca.key

# Network Configuration
listen: ":8443"
endpoints:
  - 10.0.0.1
  - 10.0.0.2

# Certificate Settings
cert_ttl: "1h"
roles:
  - os:admin
  - os:reader

# TLS Configuration
tls_cert: /etc/talosctl-oidc/tls.crt
tls_key: /etc/talosctl-oidc/tls.key
# or use insecure mode (not recommended for production)
# insecure: true

# Persistence
data_dir: /var/lib/talosctl-oidc

# Logging & Admin
audit_log: /var/log/talosctl-oidc/audit.log
admin_token: my-secret-admin-token
```

## Environment Variables

All configuration options can be set via environment variables. These variables map 1:1 to the configuration file fields.

| Config File Field | Environment Variable | Description |
|-------------------|----------------------|-------------|
| `issuer_url` | `TALOSCTL_OIDC_ISSUER_URL` | OIDC issuer URL |
| `client_id` | `TALOSCTL_OIDC_CLIENT_ID` | OIDC client ID |
| `client_secret` | `TALOSCTL_OIDC_CLIENT_SECRET` | OIDC client secret |
| `endpoints` | `TALOSCTL_OIDC_ENDPOINTS` | Comma-separated list of endpoints |
| `ca_cert` | `TALOSCTL_OIDC_CA_CERT` | Path to Talos CA certificate |
| `ca_key` | `TALOSCTL_OIDC_CA_KEY` | Path to Talos CA private key |
| `ca_cert_data` | `TALOSCTL_OIDC_CA_CERT_DATA` | Inline PEM-encoded CA certificate |
| `ca_key_data` | `TALOSCTL_OIDC_CA_KEY_DATA` | Inline PEM-encoded CA private key |
| `talos_config` | `TALOSCTL_OIDC_TALOS_CONFIG` | Path to talosconfig file (alternative to CA files) |
| `listen` | `TALOSCTL_OIDC_LISTEN` | Address to listen on (default `:8443`) |
| `cert_ttl` | `TALOSCTL_OIDC_CERT_TTL` | Certificate lifetime (default `1h`) |
| `roles` | `TALOSCTL_OIDC_ROLES` | Comma-separated list of roles (default `os:admin`) |
| `tls_cert` | `TALOSCTL_OIDC_TLS_CERT` | Path to TLS certificate |
| `tls_key` | `TALOSCTL_OIDC_TLS_KEY` | Path to TLS private key |
| `insecure` | `TALOSCTL_OIDC_INSECURE` | Set to `true` to disable TLS |
| `data_dir` | `TALOSCTL_OIDC_DATA_DIR` | Directory to persist self-signed certs |
| `audit_log` | `TALOSCTL_OIDC_AUDIT_LOG` | Path to audit log file |
| `admin_token` | `TALOSCTL_OIDC_ADMIN_TOKEN` | Bearer token for admin API |

## Deployment Examples

### Kubernetes ConfigMap

You can mount a ConfigMap as the configuration file and use a Secret for sensitive environment variables.

**ConfigMap:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: talosctl-oidc-config
data:
  config.yaml: |
    issuer_url: https://idp.example.com
    client_id: talos-client
    endpoints:
      - 192.168.1.10
    cert_ttl: 8h
    roles:
      - os:admin
```

**Deployment:**
```yaml
containers:
  - name: server
    image: ghcr.io/qjoly/talosctl-oidc-server
    args: ["serve", "--config", "/etc/config/config.yaml"]
    env:
      - name: TALOSCTL_OIDC_CA_KEY
        valueFrom:
          secretKeyRef:
            name: talos-ca
            key: ca.key
    volumeMounts:
      - name: config
        mountPath: /etc/config
```

In this example:
- General settings are managed in the ConfigMap.
- The sensitive CA key is injected via an environment variable, which overrides any value in the file (though none is set there).
