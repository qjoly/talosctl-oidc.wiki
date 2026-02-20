# Deployment — Talos System Extension

The binary is baked into a **custom Talos installer image** and runs as a managed system service (`ext-talosctl-oidc`) directly on the Talos node. No Kubernetes and no separate Linux host are required.

> **Best for:** Single-cluster setups with no existing Kubernetes infrastructure.
> **Talos minimum version:** `>= v1.6.0`

---

## How it works

1. You build an OCI extension image (`FROM scratch`) from the `Dockerfile`'s `extension` target.
2. You use the Talos `imager` container to produce a custom installer that has the extension baked in.
3. You upgrade your Talos nodes with that installer.
4. After boot, Talos runs `ext-talosctl-oidc` automatically. Configuration is provided via an `ExtensionServiceConfig` patch in the machine config.

The extension container:
- Runs `./talosctl-oidc serve` inside an isolated OCI container managed by Talos.
- Bind-mounts `/etc/ssl/certs` (read-only) so it can reach the OIDC provider over HTTPS.
- Bind-mounts `/var/lib/talosctl-oidc` (read-write, from the host EPHEMERAL partition) to persist the self-signed TLS certificate across reboots.

---

## Step 1 — Build and push the extension image

```bash
# Build only the 'extension' stage (FROM scratch, Talos-compatible format)
docker build \
  --target extension \
  -t ghcr.io/qjoly/talosctl-oidc:v0.1.0 \
  .

docker push ghcr.io/qjoly/talosctl-oidc:v0.1.0
```

The extension image layout (from the Dockerfile) is:
```
/manifest.yaml                                              ← extension metadata
/rootfs/usr/local/lib/containers/talosctl-oidc/talosctl-oidc   ← the binary
/rootfs/usr/local/etc/containers/talosctl-oidc.yaml            ← service definition
```

---

## Step 2 — Build a custom Talos installer

Use the Talos `imager` to produce an installer image that includes the extension:

```bash
TALOS_VERSION=v1.12.4
EXTENSION_REF=$(crane digest ghcr.io/qjoly/talosctl-oidc:v0.1.0)

docker run --rm -t \
  -v /dev:/dev --privileged \
  -e GITHUB_TOKEN=$(gh auth token) \
  -v "$PWD/_out:/out" \
  ghcr.io/siderolabs/imager:${TALOS_VERSION} \
  --arch amd64 \
  --system-extension-image ghcr.io/qjoly/talosctl-oidc:v0.1.0@${EXTENSION_REF} \
  installer
```

Push the result to your registry:

```bash
crane push _out/installer-amd64.tar ghcr.io/qjoly/talosctl-oidc-installer:${TALOS_VERSION}
```

> You can also produce a bootable ISO by replacing `installer` with `iso` in the imager command.

---

## Step 3 — Install or upgrade Talos nodes

**For a new installation**, set the installer image in your machine config:

```yaml
machine:
  install:
    image: ghcr.io/qjoly/talosctl-oidc-installer:v1.12.4
```

**For an existing cluster**, upgrade each node:

```bash
talosctl upgrade --image ghcr.io/qjoly/talosctl-oidc-installer:v1.12.4
```

---

## Step 4 — Configure the extension

The extension reads its configuration from an `ExtensionServiceConfig` document. Apply it as a machine config patch:

```yaml
# patch-talosctl-oidc.yaml
apiVersion: v1alpha1
kind: ExtensionServiceConfig
name: talosctl-oidc
configFiles:
  - content: |
      -----BEGIN CERTIFICATE-----
      <your Talos API CA certificate>
      -----END CERTIFICATE-----
    mountPath: /config/ca.crt
  - content: |
      -----BEGIN ED25519 PRIVATE KEY-----
      <your Talos API CA private key>
      -----END ED25519 PRIVATE KEY-----
    mountPath: /config/ca.key
environment:
  - TALOSCTL_OIDC_CA_CERT=/config/ca.crt
  - TALOSCTL_OIDC_CA_KEY=/config/ca.key
  - TALOSCTL_OIDC_ISSUER_URL=https://idp.example.com/application/o/talos-oidc/
  - TALOSCTL_OIDC_CLIENT_ID=your-client-id
  - TALOSCTL_OIDC_ENDPOINTS=10.0.0.1,10.0.0.2
  - TALOSCTL_OIDC_CERT_TTL=1h
  - TALOSCTL_OIDC_ROLES=os:admin
  - TALOSCTL_OIDC_DATA_DIR=/var/lib/talosctl-oidc
```

Apply it:

```bash
talosctl apply-config --patch @patch-talosctl-oidc.yaml
```

### Key configuration notes

- **CA cert/key** are embedded inline in `configFiles` and mounted into the container at `/config/ca.crt` and `/config/ca.key`. The CA files never touch disk on the Talos node.
- **`TALOSCTL_OIDC_DATA_DIR=/var/lib/talosctl-oidc`** persists the self-signed TLS certificate across reboots. The bind mount in `talosctl-oidc.yaml` maps this directory from the host EPHEMERAL partition into the container.
- If the data directory is not writable (e.g. the bind mount is missing), the server falls back to in-memory TLS cert generation and logs a warning. The CA PEM will change on each restart.
- See [Server Configuration](./Server-Configuration) for all available environment variables.

---

## Step 5 — Retrieve the self-signed CA

On first boot, the server generates a self-signed TLS CA and writes it to `DATA_DIR`. Fetch it so clients can trust the server:

```bash
# From the /ca HTTP endpoint (uses -k because you don't have the CA yet)
curl -k https://<talos-node-ip>:8443/ca > server-ca.pem

# Or from the extension logs on first start
talosctl logs ext-talosctl-oidc | grep -A 20 "BEGIN CERTIFICATE"
```

On subsequent reboots the same CA is reloaded from disk — you only need to fetch it once.

---

## Step 6 — Log in

```bash
talosctl-oidc login \
  --provider https://idp.example.com/application/o/talos-oidc/ \
  --client-id your-client-id \
  --server https://<talos-node-ip>:8443 \
  --server-ca server-ca.pem \
  --context-name oidc
```

---

## Managing the extension service

```bash
# Status
talosctl service ext-talosctl-oidc

# Logs
talosctl logs ext-talosctl-oidc

# Restart
talosctl service ext-talosctl-oidc restart
```

---

## Network requirements

- Port `8443/tcp` on the Talos node must be reachable from developer workstations.
- The Talos node must be able to reach the OIDC provider over HTTPS (to fetch JWKS for token validation). Ensure the provider's hostname is DNS-resolvable from the node.

---

[← Back to Home](./Home)
