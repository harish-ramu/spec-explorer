---
feature: emergency-access
status: illustrative-test-fixture
---

# Emergency Access

This fictional feature is for testing the spec browser.

## REQ-EA-012 — Guardian access request

A sample guardian may submit an access request. An explicit approval decision is required before the sample system grants access.

### Acceptance criteria

| Scenario | Expected behavior |
|---|---|
| Request approved | Restrict the grant to declared permissions |
| Request denied | Record denial and do not create a grant |
| Approval pending | Keep the request pending |

<!-- guardian-audit-marker: this comment is intentionally hidden in ordinary Markdown rendering. It must remain searchable. -->

### Constraints

- A rejected request must not create an access grant.
- All decisions require an audit event.
- The original source includes the sample Unicode text: ಕನ್ನಡ, café, 🚀.

## REQ-EA-013 — Cancellation

A pending request may be canceled. The design for this requirement is intentionally missing in the fixture.

## REQ-DUP-001 — Request visibility

The guardian can view the sample request status. This ID collides with the Authentication feature.
