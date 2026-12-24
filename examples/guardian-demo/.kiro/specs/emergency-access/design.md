# Emergency Access Design

The sample service illustrates a linked feature.

## Request lifecycle — REQ-EA-012

An approval action validates the request state and declared permissions.

```mermaid
flowchart TD
  A[Request] --> B{Approved?}
  B -->|Yes| C[Grant restricted access]
  B -->|No| D[Record denial]
  C --> E[Audit event]
  D --> E
```

### API contract

```http
POST /sample/requests
Content-Type: application/json
```

### Invalid diagram fixture

```mermaid
this is deliberately invalid diagram syntax !
```

## Orphan reference

REQ-EA-999 has no declaration. The viewer should report an unresolved reference.

[Unknown anchor](requirements.md#does-not-exist)
