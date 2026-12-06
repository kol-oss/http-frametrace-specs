# ADR-0002: Docker-based isolated simulation runtime

- **Status:** Accepted
- **Date:** 2026-12-06
- **Owners:** Backend, Platform
- **Related:** `DOC-LIFE-01`, `DOC-NETEM-01`, `DOC-ISO-01`, `NFR-PORT-01`

## Context
Simulations require controlled network conditions and protocol behavior without exposing host system or other users.

## Decision
Run each simulation in isolated Docker containers/networks managed by backend through Docker Engine API. Use Linux `tc netem` in container/network namespace for impairments. Support Windows+Docker Desktop and native Linux.

## Consequences
- Positive: reproducible local runtime, isolation, cleanup control.
- Negative: requires Docker; Windows depends on Docker Desktop Linux backend.

## Alternatives considered
- Host-process simulation — rejected due to weak isolation and harder netem control.
- Kubernetes Jobs — rejected as overkill for local single-host MVP.

## Links
- [Environment lifecycle](../../functional-requirements/backend/docker-orchestration/environment-lifecycle.md)
