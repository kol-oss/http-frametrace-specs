# Security and Privacy

## Rules

- `ENG-SEC-01` Authentication MUST use OIDC (Google/GitHub) only; no local passwords.
- `ENG-SEC-02` Session cookies MUST be `HttpOnly`, `Secure` (except explicit local non-HTTPS dev override), and `SameSite=Lax` or stricter.
- `ENG-SEC-03` All protected endpoints MUST enforce authenticated user ownership checks.
- `ENG-SEC-04` Simulation configs MUST be schema-validated and allowlisted; no shell commands, arbitrary image names, or external targets.
- `ENG-SEC-05` Captured traces MUST be sanitized before storage/return; raw traces MUST NOT be exposed to frontend.
- `ENG-SEC-06` Logs MUST NOT contain tokens, secrets, private keys, or raw sensitive headers.
- `ENG-SEC-07` Docker access MUST use least privilege; runner containers MUST NOT mount host secrets.
- `ENG-SEC-08` Exports MUST contain only canonical sanitized fields.

## Enforcement

- Backend unit tests for sanitization and validation.
- API integration tests for auth/ownership.
- Code review checklist for secrets/logging.
- Runtime repo secret scanning/SAST as configured.
