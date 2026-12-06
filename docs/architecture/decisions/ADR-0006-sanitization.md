# ADR-0006: Sanitization before exposure

- **Status:** Accepted
- **Date:** 2026-12-06
- **Owners:** Backend
- **Related:** `CAP-SAN-01`, `CAP-SAN-02`, `NFR-SEC-02`

## Context
Protocol traces may contain sensitive headers, tokens, or internal identifiers.

## Decision
Sanitize and whitelist fields during normalization. Do not expose raw traces to frontend. Do not retain raw traces after successful normalization.

## Consequences
- Positive: safer exports/UI, lower storage footprint.
- Negative: some low-level debug data unavailable unless explicitly added to sanitized model.

## Alternatives considered
- Store raw traces and sanitize on read — rejected for higher leak risk and storage cost.

## Links
- [Capture & normalization](../../functional-requirements/backend/log-capture/capture-normalization.md)
