# Contract and Data Mapping Rule

- Any change to an external interface (HTTP API, event, message, schema, payload, error model, auth, pagination, idempotency) MUST update the canonical contract in the same change.
- Any change to a field's meaning, source, transformation, nullability, fallback, enum, or exclusion MUST update the canonical data mapping in the same change.
- Functional requirements must link to the contract/mapping; they must not restate field transformations or payload schemas as prose copies.
- If the contract is generated from code, the generated artifact is canonical only when the contract policy says so; the generated output must still be published/checked in the shared spec workflow.
