# Talos Roles Reference

Talos Linux controls access to its API through **roles** embedded in client certificates. The role (or roles) assigned to a user determines which `talosctl` commands they can run.

`talosctl-oidc` writes these roles into the `Organization` (`O=`) field of the ephemeral client certificate it issues. You choose which roles to assign either statically (via `roles`) or dynamically (via [RBAC rules](RBAC)).

> **Source of truth:** roles are defined in [`pkg/machinery/role/role.go`](https://github.com/siderolabs/talos/blob/main/pkg/machinery/role/role.go) in the Talos repository. This page reflects Talos 1.4+ (when `os:operator` was introduced).

---

## Available Roles

| Role string | Summary |
|-------------|---------|
| `os:admin` | Full access — every API is available |
| `os:operator` | Read-only + node maintenance (reboot, shutdown, services, etcd ops) — no secret access |
| `os:reader` | Read-only APIs that do not expose secrets |
| `os:etcd:backup` | Single-purpose: `talosctl etcd snapshot` only |
| `os:impersonator` | Allows acting as another user/role (advanced / internal use) |

---

## Role Details

### `os:admin`

Grants access to every Talos API endpoint, including destructive and secret-exposing operations.

**Use for:** cluster administrators who need full control.

**Exclusive to this role:**

| `talosctl` command | API method |
|--------------------|------------|
| `apply-config` | `ApplyConfiguration` |
| `bootstrap` | `Bootstrap` |
| `copy` | `Copy` |
| `etcd forfeit-leadership` | `EtcdForfeitLeadership` |
| `etcd leave` | `EtcdLeaveCluster` |
| `etcd recover` | `EtcdRecover` |
| `etcd remove-member` | `EtcdRemoveMemberByID` |
| `etcd downgrade` | `EtcdDowngradeEnable/Cancel/Validate` |
| `gen config` (via API) | `GenerateClientConfiguration` |
| `kubeconfig` | `Kubeconfig` |
| `meta write/delete` | `MetaWrite` / `MetaDelete` |
| `read` (arbitrary file) | `Read` |
| `reset` | `Reset` |
| `rollback` | `Rollback` |
| `upgrade` | `Upgrade` |
| `image import/remove` | `ImageService/Import`, `ImageService/Remove` |
| `debug container-run` | `DebugService/ContainerRun` |
| `storage wipe` | `StorageService/BlockDeviceWipe` |
| COSI state write | `State/Create`, `State/Destroy`, `State/Update` |

---

### `os:operator`

A superset of `os:reader` that adds maintenance operations — actions that affect the node's runtime state but do **not** expose secrets.

Added in **Talos 1.4**.

**Use for:** on-call engineers, SREs, or automation that needs to restart services or reboot nodes but should not access cluster secrets.

**Capabilities beyond `os:reader`:**

| `talosctl` command | API method |
|--------------------|------------|
| `reboot` | `Reboot` |
| `shutdown` | `Shutdown` |
| `restart` (process) | `Restart` |
| `service start/stop/restart` | `ServiceStart`, `ServiceStop`, `ServiceRestart` |
| `image pull` | `ImageService/Pull`, `ImagePull` |
| `pcap` (packet capture) | `PacketCapture` |
| `etcd alarm disarm` | `EtcdAlarmDisarm` |
| `etcd defragment` | `EtcdDefragment` |
| `etcd snapshot` | `EtcdSnapshot` |

---

### `os:reader`

Read-only access to APIs that do **not** expose sensitive data. No secrets, no kubeconfig, no file reads, no mutations.

**Use for:** monitoring systems, dashboards, developers who only need to inspect cluster state.

**Available APIs:**

| `talosctl` command | API method |
|--------------------|------------|
| `version` | `Version` |
| `get` / `list` (resources) | `State/Get`, `State/List`, `State/Watch` |
| `health` | `ClusterService/HealthCheck` |
| `dmesg` | `Dmesg` |
| `events` | `Events` |
| `logs` | `Logs`, `LogsContainers` |
| `containers` | `Containers` |
| `processes` | `Processes` |
| `stats` | `Stats` |
| `service list` | `ServiceList` |
| `image list` | `ImageService/List`, `ImageList` |
| `memory` | `Memory` |
| `mounts` | `Mounts` |
| `cpu` | `CPUInfo`, `CPUFreqStats` |
| `disk-usage` | `DiskUsage`, `DiskStats` |
| `hostname` | `Hostname` |
| `load-avg` | `LoadAvg` |
| `network-device-stats` | `NetworkDeviceStats` |
| `netstat` | `Netstat` |
| `system-stat` | `SystemStat` |
| `time` | `TimeService/Time`, `TimeService/TimeCheck` |
| `disks` (list) | `StorageService/Disks` |
| `etcd member list` | `EtcdMemberList` |
| `etcd alarm list` | `EtcdAlarmList` |
| `etcd status` | `EtcdStatus` |
| `inspect controller-runtime` | `InspectService/ControllerRuntimeDependencies` |

---

### `os:etcd:backup`

A narrow, single-purpose role for automated backup systems.

**Use for:** backup jobs that only need to run `talosctl etcd snapshot`.

**Available APIs:**

| `talosctl` command | API method |
|--------------------|------------|
| `etcd snapshot` | `EtcdSnapshot` |
| `etcd member list` | `EtcdMemberList` |
| `etcd alarm list` | `EtcdAlarmList` |
| `etcd status` | `EtcdStatus` |

---

### `os:impersonator`

Allows the bearer to act on behalf of another user or role. Used internally by Talos (e.g. by `apid` when proxying requests between nodes), but can be granted for advanced delegation scenarios.

---

## Role Hierarchy

```
os:admin          ← everything
  └─ os:operator  ← os:reader + maintenance ops
       └─ os:reader ← read-only, no secrets

os:etcd:backup    ← standalone, etcd snapshot only
os:impersonator   ← standalone, delegation/proxying
```

---

## Choosing the Right Role

| Persona | Recommended role |
|---------|-----------------|
| Cluster administrator | `os:admin` |
| On-call / SRE (maintenance but no secrets) | `os:operator` |
| Developer / observer | `os:reader` |
| Automated etcd backup job | `os:etcd:backup` |

---

## Combining Roles

Multiple roles can be assigned to a single certificate — they are additive. In `talosctl-oidc` config:

```yaml
roles:
  - os:reader
  - os:etcd:backup
```

Or with RBAC:

```yaml
rbac:
  rules:
    - claim: groups
      value: backup-operators
      roles:
        - os:reader
        - os:etcd:backup
```

---

## Version Compatibility

| Role | Available since |
|------|----------------|
| `os:admin` | Talos 1.0 |
| `os:reader` | Talos 1.0 |
| `os:etcd:backup` | Talos 1.0 |
| `os:operator` | Talos 1.4 |

If you assign `os:operator` against a Talos node older than 1.4, it will be treated as an unknown role and access will be denied. Use `os:reader` or `os:admin` for older clusters.

---

[← Back to RBAC](RBAC) | [← Back to Home](Home)
