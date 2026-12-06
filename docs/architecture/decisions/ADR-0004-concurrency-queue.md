# ADR-0004: Bounded global concurrency with per-user limit and FIFO queue

- **Status:** Accepted
- **Date:** 2026-12-06
- **Owners:** Backend
- **Related:** `JOB-RUN-02`, `JOB-QUEUE-01`, `JOB-QUEUE-02`, `NFR-PERF-01`

## Context
Simulations use real containers and network emulation. An average local machine cannot safely run many simulations in parallel without resource contention and timing distortion. Users also must not run multiple simulations at once.

## Decision
Enforce one active run per user. Use a global FIFO queue with bounded concurrent execution. Default `MAX_CONCURRENT_RUNS=2` (configurable; recommended 1-3 depending on host). Use atomic claim/lock for scheduler admission. Queue is durable (DB/Redis-backed reference implementation).

## Consequences
- Positive: predictable load, fair access, simple UX, preserves educational timing quality.
- Negative: users may wait in queue when capacity is full.

## Alternatives considered
- Global single-run sequential only — rejected because it wastes capacity for multiple users.
- Unlimited parallelism — rejected due to host overload and distorted results.
- External workflow engine — rejected as overkill for MVP.

## Links
- [Run lifecycle](../../functional-requirements/backend/job-management/job-lifecycle.md)
