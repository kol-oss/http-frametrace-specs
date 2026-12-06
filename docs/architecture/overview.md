# Architecture Overview

## System Context

Actors:
- Authenticated user (Student/Developer/Educator) via browser.
- Google/GitHub OIDC providers.

System:
- `http-frametrace` web platform (frontend + backend + simulation runtime).

External/local infrastructure:
- Docker Engine / Docker Desktop (Linux container backend).
- PostgreSQL (persistent data).
- Redis (queue/coordination/ephemeral state).

## Containers

| Container | Responsibility |
|---|---|
| Frontend SPA (React) | Workspace UI, auth entry, config editing, run control, timeline rendering, import/export/clean |
| Backend API (Go) | OIDC session, validation, scenario CRUD, run lifecycle, queue/scheduler, result API |
| Runner orchestrator (Go, backend module) | Docker API control, netem, capture, normalization, cleanup |
| Simulation client runner (Docker image) | Generates configured HTTP/2 or HTTP/3 traffic |
| Simulation server (Docker image) | Controlled target server for protocol requests |
| PostgreSQL | Users, saved scenarios, run records |
| Redis | Queue, locks, transient run coordination/state |

## Trust Boundaries

- Browser is untrusted for authorization decisions; backend enforces ownership.
- OIDC callbacks are untrusted until validated.
- Simulation containers are isolated runtime environments; no user code injection.
- Captured traces are untrusted until sanitized/normalized.

## Key Constraints

- Local deployment: Windows + Docker Desktop or native Linux.
- One active run per user.
- Global concurrent run limit (default 2).
- No external traffic targets.
