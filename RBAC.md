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

### Keycloak

Keycloak can send roles in several claims depending on how mappers are configured. Use a "User Realm Role" mapper to expose roles as a flat array:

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

Dex forwards group membership from upstream connectors in the `groups` claim as a string array:

```yaml
rbac:
  rules:
    - claim: groups
      value: talos-admins
      roles:
        - os:admin
```

### Google / Generic OIDC

If your provider doesn't expose a `groups` claim, you can match on any claim present in the ID token, including `email`:

```yaml
rbac:
  rules:
    - claim: email
      value: alice@example.com
      roles:
        - os:admin
```

---

## Multiple Matching Rules

When a user matches more than one rule, roles from all matching rules are combined. For example:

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

A user in both `developers` and `sre` receives `os:reader` + `os:admin` — effectively full admin access.

---

## Debugging RBAC

Set `DEBUG=1` on the server to see detailed per-rule evaluation in the logs:

```
[DEBUG] [RBAC] Evaluating 3 RBAC rules against claims
[DEBUG] [RBAC] Rule 1: checking claim 'groups' = '[platform-admins developers]' against expected value 'platform-admins'
[DEBUG] [RBAC]   -> checking []interface{} with 2 items
[DEBUG] [RBAC]     item 0: platform-admins
[DEBUG] [RBAC]     -> MATCH at index 0
[DEBUG] [RBAC] Rule 1: MATCH! Assigning roles: [os:admin]
[DEBUG] [RBAC] RBAC evaluation complete. Assigned roles: [os:admin]
```

```bash
DEBUG=1 talosctl-oidc serve --config config.yaml
```

---

## Common Issues

### User always gets 403 Forbidden

`roles` is set to `[]` and no RBAC rule matched. Enable `DEBUG=1` to see what claims and values are present in the token and verify the claim name and value exactly match what your provider sends.

### Claim value contains unexpected content

Some providers (e.g. Authentik) include the provider name as part of the group name (`"authentik Admins"` is one string, not two groups). Use the exact full string as the `value` in your rule.

### Rules match but roles look wrong

Make sure you ran `talosctl-oidc logout` to clear the cached OIDC token before testing. A valid cached token reuses the old certificate without re-issuing.

---

[← Back to Home](Home) | [Talos Roles Reference →](Talos-Roles)
