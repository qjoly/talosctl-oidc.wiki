# Role-Based Access Control (RBAC)

RBAC lets you map OIDC token claims (such as group membership) to different Talos roles dynamically, so different users or groups receive only the permissions they need instead of a single static set of roles.

---

## Overview

Without RBAC, every authenticated user receives the same roles listed under `roles` in the server config. With RBAC, the server inspects the validated ID token and evaluates a list of mapping rules:

1. Rules are evaluated in order against the claims in the ID token.
2. **All** matching rules' roles are combined (union — a user in both `developers` and `sre` gets the union of both rule sets).
3. If no rule matches, the user receives the static `roles` list as a fallback.
4. If `roles` is also empty and no rule matches, the server returns **`403 Forbidden`** (least-privilege enforcement).

---

## Configuration

Add an `rbac` block to your `config.yaml`:

```yaml
# Fallback roles when no RBAC rule matches.
# Set to [] to deny access when no rule matches (least-privilege mode).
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

    - claim: department
      value: sre
      roles:
        - os:admin
```

### Rule Fields

| Field | Required | Description |
|-------|----------|-------------|
| `claim` | Yes | The OIDC claim name to inspect (e.g. `groups`, `roles`, `email`) |
| `value` | Yes | The expected value that must appear in the claim |
| `roles` | Yes | Talos roles to grant when this rule matches |

---

## Supported Claim Value Formats

Different OIDC providers encode claim values differently. The RBAC engine handles all common formats automatically:

| Format | Example token claim | Match behaviour |
|--------|---------------------|-----------------|
| Plain string | `"platform-admins"` | Exact match |
| Space-separated string | `"group1 group2 group3"` | Splits on whitespace, checks each token |
| JSON array of strings | `["platform-admins", "developers"]` | Checks each element |

---

## Available Talos Roles

| Role | Description |
|------|-------------|
| `os:admin` | Full administrative access to all Talos API operations |
| `os:reader` | Read-only access (inspect nodes, services, and configuration) |
| `os:etcd:backup` | Permission to trigger etcd backups |

---

## Behaviour Summary

| RBAC configured | Static `roles` | Rule matched | Result |
|-----------------|----------------|--------------|--------|
| No | `[os:admin]` | — | `os:admin` for all users |
| Yes | `[os:reader]` | Yes | Matched rules' roles (static ignored) |
| Yes | `[os:reader]` | No | `os:reader` (fallback) |
| Yes | `[]` | Yes | Matched rules' roles |
| Yes | `[]` | No | **403 Forbidden** |

---

## Provider-specific Examples

### Authentik

Authentik sends group membership as a JSON array in the `groups` claim. The value in each array element is the **full group display name** as configured in Authentik (spaces are part of the name, not separators):

```yaml
rbac:
  rules:
    - claim: groups
      value: "authentik Admins"
      roles:
        - os:admin
    - claim: groups
      value: Developers
      roles:
        - os:reader
```

To verify what Authentik sends, enable `DEBUG=1` on the server and inspect the claim dump in the logs after a login attempt.

### Keycloak

Keycloak can send roles in several claims depending on how mappers are configured:

- **`roles`** — a flat array if you add a "User Realm Role" mapper
- **`realm_access.roles`** — nested object (not directly supported; use a mapper to flatten it)
- **Custom claim** — configure a protocol mapper to emit a custom claim

```yaml
rbac:
  rules:
    - claim: roles
      value: talos-admin
      roles:
        - os:admin
    - claim: roles
      value: talos-reader
      roles:
        - os:reader
```

### Dex

Dex forwards group membership from upstream connectors in the `groups` claim as a string array, using the same format as the main example above:

```yaml
rbac:
  rules:
    - claim: groups
      value: talos-admins
      roles:
        - os:admin
```

### Google / Generic OIDC

If your provider doesn't expose a `groups` claim, you can use any claim present in the ID token, including `email`:

```yaml
rbac:
  rules:
    - claim: email
      value: alice@example.com
      roles:
        - os:admin
    - claim: email
      value: bob@example.com
      roles:
        - os:reader
```

---

## Multiple Matching Rules

When a user matches more than one rule, the roles from all matching rules are combined. For example, if a user is in both `developers` and `sre`:

```yaml
rbac:
  rules:
    - claim: groups
      value: developers
      roles:
        - os:reader
    - claim: groups
      value: sre
      roles:
        - os:admin
```

The user receives both `os:reader` and `os:admin` — in practice, `os:admin` covers everything `os:reader` does, so they get full admin access.

---

## Debugging RBAC

Set `DEBUG=1` on the server to see detailed per-rule evaluation in the log output:

```
[DEBUG] [RBAC] Evaluating 3 RBAC rules against claims
[DEBUG] [RBAC] Rule 1: checking claim 'groups' = '[platform-admins developers]' against expected value 'platform-admins'
[DEBUG] [RBAC]   matchesValue: type=[]interface {}, value=[platform-admins developers], expected=platform-admins
[DEBUG] [RBAC]   -> checking []interface{} with 2 items
[DEBUG] [RBAC]     item 0: platform-admins
[DEBUG] [RBAC]     -> MATCH at index 0
[DEBUG] [RBAC] Rule 1: MATCH! Assigning roles: [os:admin]
[DEBUG] [RBAC] Rule 2: checking claim 'groups' = '[platform-admins developers]' against expected value 'developers'
[DEBUG] [RBAC]     item 0: platform-admins
[DEBUG] [RBAC]     item 1: developers
[DEBUG] [RBAC]     -> MATCH at index 1
[DEBUG] [RBAC] Rule 2: MATCH! Assigning roles: [os:reader]
[DEBUG] [RBAC] RBAC evaluation complete. Assigned roles: [os:admin os:reader]
```

To enable debug mode:

```bash
# Server
DEBUG=1 talosctl-oidc serve --config config.yaml
```

---

## Common Issues

### User always gets 403 Forbidden

- `roles` is set to `[]` and no RBAC rule matched.
- Check that the claim name and value in your rule exactly match what the OIDC provider sends.
- Enable `DEBUG=1` to see what claims and values are present in the token.

### Claim value contains unexpected content

Some providers (e.g. Authentik) include the provider name as part of the group name (e.g. `"authentik Admins"` is one string, not two separate groups). Use the exact full string as the `value` in your rule.

### Rules match but roles look wrong in `talosctl config info`

The Talos roles are embedded in the issued client certificate's **Organization** (`O=`) field. If you see unexpected roles:

1. Make sure you ran `talosctl-oidc logout` to clear the cached OIDC token before testing a new config.
2. Run `talosctl-oidc login` again (a cached valid token will reuse the old certificate without re-issuing).
3. Decode the certificate from `~/.talos/config` and inspect the `O=` field to confirm what the server actually issued.

---

[← Back to Home](./Home) | [Talos Roles Reference →](./Talos-Roles) | [Server Configuration →](./Server-Configuration)
