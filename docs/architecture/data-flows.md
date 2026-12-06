# Data Flows

## 1. Sign-in Flow

```text
Browser -> Backend /auth/login/{provider} -> OIDC Provider
OIDC Provider -> Backend /auth/callback/{provider}
Backend validates token/claims -> creates session -> redirects to workspace
Browser -> /me -> receives user profile
```

## 2. Submit Run Flow

```text
Browser -> POST /runs (config)
Backend: validate schema/rules -> check user active run -> check capacity
  if capacity available: create run=running/queued-start -> schedule
  if full: create run=queued
Backend -> returns run status
Scheduler -> claims queued run (atomic) -> creates Docker network/containers
Scheduler -> applies netem -> starts workload -> captures traces
Scheduler -> normalizes + computes metrics + attaches annotations
Scheduler -> stores transient result -> marks completed -> cleanup
Browser polls /runs/{id} then GET /runs/{id}/result
```

## 3. Cancel Flow

```text
Browser -> POST /runs/{id}/cancel
Backend: verify owner + state==queued -> mark cancelled
Scheduler: never starts cancelled run
Backend -> cleanup if any reserved resources exist
```

## 4. Export/Import Flow

```text
Export (no result): frontend serializes config -> downloads JSON
Export (result): frontend serializes config+run metadata+timeline+metrics -> downloads JSON
Import: frontend validates JSON schema -> restores config; if result bundle valid, restores timeline/metrics client-side
```
