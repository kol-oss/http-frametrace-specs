# Docker Orchestration & Netem (`DOC`)

Defines isolated runtime environment behavior.

## Requirements

- `DOC-LIFE-01` The system MUST create an isolated simulation environment per run using Docker containers and a dedicated network.
- `DOC-LIFE-02` The system MUST run simulation traffic only against controlled in-platform server endpoints inside the simulation environment.
- `DOC-LIFE-03` The system MUST destroy run-owned containers, networks, and temporary volumes after the run reaches a terminal state.
- `DOC-LIFE-04` The system MUST perform orphan-resource reconciliation on backend startup for runs left in non-terminal runtime states.
- `DOC-LIFE-05` The system MUST apply per-run resource limits (CPU, memory, process/container count as configured) to prevent a single run from exhausting the host.
- `DOC-NETEM-01` The system MUST apply configured network impairment using Linux `tc netem` for supported parameters (latency, jitter, packet loss, bandwidth limit).
- `DOC-NETEM-02` The system MUST fail the run with a sanitized error when required runtime isolation or netem setup cannot be completed.
- `DOC-NETEM-03` The system MUST support execution on Windows with Docker Desktop (Linux container backend) and on native Linux Docker Engine.

## Related

- [ADR-0002](../../../architecture/decisions/ADR-0002-docker-runtime.md)
- [Quality attributes](../../../architecture/quality-attributes.md)
