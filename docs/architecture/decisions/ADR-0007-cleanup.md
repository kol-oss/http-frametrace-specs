# ADR-0007: Guaranteed environment cleanup and reconciliation

- **Status:** Accepted
- **Date:** 2026-12-06
- **Owners:** Backend, Platform
- **Related:** `DOC-LIFE-03`, `DOC-LIFE-04`, `NFR-REL-01`, `NFR-REL-02`

## Context
Containerized runs can fail mid-way and leave orphaned resources.

## Decision
Every run has a terminal-state cleanup path. Backend performs startup reconciliation for orphaned run resources and marks inconsistent runs safely.

## Consequences
- Positive: prevents resource leaks and cross-run interference.
- Negative: requires careful idempotent cleanup logic.

## Alternatives considered
- Best-effort cleanup only on success — rejected due to leaks on failure.

## Links
- [Environment lifecycle](../../functional-requirements/backend/docker-orchestration/environment-lifecycle.md)
