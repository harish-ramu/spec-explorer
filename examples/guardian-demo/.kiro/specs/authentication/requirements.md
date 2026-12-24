# Authentication

## REQ-AUTH-001 — Sign in

A registered sample user can sign in. Return a generic error after invalid credentials.

### Acceptance criteria

- A valid account can sign in.
- Invalid credentials do not reveal whether an account exists.

## REQ-DUP-001 — Session visibility

The user can view the active session. This ID is deliberately reused in another feature to test ambiguity.
