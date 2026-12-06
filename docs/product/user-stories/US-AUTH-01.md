## `US-AUTH-01` — Sign in to workspace

**Status:** Active
**Actor:** Student / Developer
**Goal:** Sign in with a trusted identity provider so I can access the workspace and my saved scenarios.
**Value:** Prevents anonymous abuse and associates saved scenarios with an owner.
**Journey context:** Entry point before using [run-simulation](../journeys/run-simulation.md).
**Covers:** `AUTH-SESSION-01`, `AUTH-SESSION-02`, `AUTH-SESSION-03`, `AUTH-USER-01`, `CFG-WS-01`
**Out of scope:** Local password registration, roles, admin users.

### Narrative
A user opens http-frametrace and sees a sign-in option. They authenticate via Google or GitHub using OpenID Connect. After successful authentication they land in the workspace and can see their account identity in the header.

### Acceptance signals
- Unauthenticated user cannot access workspace data or run controls.
- Successful OIDC sign-in creates an authenticated session.
- Header shows avatar, name, email, and logout action.

### Open questions
- None.
