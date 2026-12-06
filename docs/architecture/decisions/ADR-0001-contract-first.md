# ADR-0001: Contract-first API and schemas

- **Status:** Accepted
- **Date:** 2026-12-06
- **Owners:** Backend, Frontend
- **Related:** `SIM-CFG-02`, `CFG-EXPORT-01`, `CAP-NORM-01`, `MET-SUM-04`

## Context
Frontend and backend are separate repositories. Simulation config, run status, timeline, and exports must remain consistent across UI, API, and tests.

## Decision
Use contract-first canonical contracts in `docs/contracts/` (OpenAPI 3.1 + JSON Schema). Runtime code and tests conform to contracts; generated types/clients are allowed.

## Consequences
- Positive: stable integration boundary, testable validation, portable export/import schemas.
- Negative: requires discipline to update contracts before/with implementation.

## Alternatives considered
- Code-first only — rejected because it risks drift and weakens cross-repo traceability.

## Links
- [Contract policy](../../contracts/policy.md)
