# API Conventions

## Scope

Applies to backend REST API and frontend API client.

## Rules

- `ENG-API-01` REST endpoints MUST be versioned under `/api/v1`.
- `ENG-API-02` Resource names MUST use plural nouns (`/scenarios`, `/runs`).
- `ENG-API-03` JSON field names MUST use `snake_case`.
- `ENG-API-04` Timestamps MUST be ISO-8601 UTC strings.
- `ENG-API-05` Error responses MUST follow the canonical error schema (`error.code`, `error.message`, optional `details`, `request_id`).
- `ENG-API-06` Validation failures MUST return HTTP 400 with field-level details.
- `ENG-API-07` Authentication failures MUST return HTTP 401; authorization/ownership failures MUST return HTTP 404 or 403 per endpoint policy (default 404 to avoid resource leak).
- `ENG-API-08` State conflicts (active run exists, cancel not allowed) MUST return HTTP 409.
- `ENG-API-09` Endpoints that create runs MUST accept optional `idempotency_key`.
- `ENG-API-10` Contracts in `docs/contracts/` are canonical; implementation MUST NOT silently diverge.

## Enforcement

- OpenAPI/JSON Schema validation in CI (runtime repos).
- Contract tests in backend and frontend integration tests.
