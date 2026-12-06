# ADR-0003: Protocol capture and canonical normalization

- **Status:** Accepted
- **Date:** 2026-12-06
- **Owners:** Backend
- **Related:** `CAP-H2-01`, `CAP-H3-01`, `CAP-NORM-01`, `TIM-VIEW-01`

## Context
HTTP/3 provides qlog; HTTP/2 needs frame/event capture. UI needs one timeline model.

## Decision
Capture HTTP/3 via qlog and HTTP/2 via instrumented frame/event trace. Normalize both into a canonical timeline event schema with derived state snapshots and annotations.

## Consequences
- Positive: one UI model, easier education/comparison by separate runs, safer sanitized output.
- Negative: requires normalization mapping and event taxonomy maintenance.

## Alternatives considered
- Show raw qlog/frame logs directly — rejected due to poor UX and sanitization risk.
- Raw PCAP-first — rejected as low-level and hard to map to educational states.

## Links
- [Capture & normalization](../../functional-requirements/backend/log-capture/capture-normalization.md)
