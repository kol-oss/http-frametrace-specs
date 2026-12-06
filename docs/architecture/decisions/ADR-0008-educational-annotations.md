# ADR-0008: Curated static educational annotations

- **Status:** Accepted
- **Date:** 2026-12-06
- **Owners:** Product, Backend, Frontend
- **Related:** `ANN-EVT-01`, `ANN-EVT-02`, `ANN-EVT-03`, `NFR-USE-01`

## Context
The platform's goal is educational explanation of protocol behavior with authoritative references.

## Decision
Use a curated static annotation catalog mapped to canonical event types/states. Each annotation includes what happened, why, and RFC reference(s). No runtime AI generation.

## Consequences
- Positive: deterministic, reviewable, accurate, testable content.
- Negative: requires curation/maintenance when event taxonomy changes.

## Alternatives considered
- Runtime AI-generated explanations — rejected for MVP due to non-determinism and accuracy risk.

## Links
- [Educational annotations](../../functional-requirements/backend/annotations/educational-annotations.md)
