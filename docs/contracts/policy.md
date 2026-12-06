# Contract Policy

## Authority

- Contract-first for the shared REST API and JSON schemas in this repository.
- `docs/contracts/openapi.yaml` and `docs/contracts/schemas/*.json` are canonical interface contracts.
- Runtime implementations MUST conform to these contracts. Generated clients/types MAY be produced from them.

## Versioning

- API uses a URL version prefix (`/api/v1`).
- Schema files include `schema_version` where applicable.
- Backward-compatible additions (new optional fields/endpoints) are minor changes.
- Breaking changes (removed/renamed fields, type changes, semantic changes, required-field additions) require a new API/schema version or explicit migration note and ADR update.

## Compatibility Rules

- Producers MUST NOT remove or change meaning of existing fields without a versioned breaking change.
- Consumers MUST ignore unknown additive fields.
- Enum expansions are backward-compatible for consumers that handle unknown values defensively; backend validation remains authoritative.

## Error Model

- Errors use a JSON object with `error.code`, `error.message`, `error.details` (optional), and `error.request_id`.
- Validation errors include field-level details.

## Auth

- Protected endpoints require authenticated session.
- OIDC providers: Google and GitHub.

## Idempotency and Safety

- Run submission accepts an optional client-generated `idempotency_key` to prevent double-submit retries from creating duplicate runs.
- Cancel is idempotent for an already cancelled queued run owned by the same user.

## Change Control

- Any interface change MUST update OpenAPI/schema and affected data mappings in the same change (see AGENTS rule 5).
