# ADR-0005: OIDC-only authentication

- **Status:** Accepted
- **Date:** 2026-12-06
- **Owners:** Backend
- **Related:** `AUTH-SESSION-01`, `AUTH-SESSION-02`, `NFR-SEC-01`

## Context
The platform needs low-friction sign-in and bot resistance without handling passwords.

## Decision
Use OpenID Connect with Google and GitHub. No local password auth.

## Consequences
- Positive: no password storage, simpler security posture.
- Negative: depends on external IdP availability/configuration.

## Alternatives considered
- Local username/password — rejected due to credential handling risk and unnecessary scope.

## Links
- [Authentication](../../functional-requirements/backend/auth/authentication.md)
