# Authentication (`AUTH`)

Defines sign-in, session, and identity behavior.

## Requirements

- `AUTH-SESSION-01` The system MUST authenticate users using OpenID Connect with Google and GitHub as identity providers.
- `AUTH-SESSION-02` The system MUST NOT implement local password registration or local password-based sign-in.
- `AUTH-SESSION-03` The system MUST create an authenticated server-side session (or equivalent signed session mechanism) only after successful OIDC callback validation.
- `AUTH-SESSION-04` The system MUST provide a logout action that invalidates the user's active application session.
- `AUTH-USER-01` The system MUST expose the authenticated user's display name, email, and avatar URL (when provided by the identity provider) to the frontend.
- `AUTH-USER-02` The system MUST associate saved scenarios and run records with the authenticated user identifier.

## Acceptance scenarios

| ID | Given | When | Then | Covers |
|---|---|---|---|---|
| `AC-AUTH-SESSION-01` | An unauthenticated user | They open a protected workspace API | The system denies access with an authentication error | `AUTH-SESSION-03`, `AUTH-OWN-02` |
| `AC-AUTH-SESSION-02` | A user completes Google or GitHub OIDC login | The callback is validated | The user is redirected to workspace with an active session | `AUTH-SESSION-01`, `AUTH-SESSION-03` |

## Related

- [US-AUTH-01](../../../product/user-stories/US-AUTH-01.md)
- [OpenAPI](../../../contracts/openapi.yaml)
