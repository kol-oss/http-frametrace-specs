# Scope

## In Scope (MVP)

### Access
- OpenID Connect sign-in with Google and GitHub.
- Authenticated access to workspace.
- Single user role (all authenticated users have the same permissions).

### Workspace
- Single-page workspace with header controls and scenario/timeline areas.
- Header controls: Import, Export, Save, Submit/Cancel/Processing run control, Clean result control, account block (avatar, name, email, logout).
- Scenario configuration for protocol, 96-slot client mix, start mode, network profile, and duration.

### Simulation
- One active simulation per user.
- Global bounded concurrent execution with FIFO queue.
- Docker-isolated simulation runtime.
- `tc netem` network impairment.
- HTTP/2 and HTTP/3 runs against controlled in-platform server.
- User-selectable duration (15-30 seconds, default 15).
- Cancel allowed only while run is queued (not yet taken into processing/running).

### Results and Learning
- Normalized timeline for a completed run.
- Per-client, server, and overall system state inspection by selected time/event.
- Step back/forward through events.
- Curated educational annotations with RFC references.
- Summary metrics.

### Persistence and Portability
- Save/list/load/rename/delete scenario configurations in DB for the signed-in user.
- No server-side saved run history.
- Export JSON: config-only when no result exists; full bundle (config + timeline + metrics + metadata) when result exists.
- Import JSON config or full bundle (timeline/metrics loaded client-side when present).
- Client-side retention of latest result (browser storage as available) with explicit Clean action.

## Out of Scope (MVP)

- Side-by-side HTTP/2 vs HTTP/3 comparison view.
- Server-side persisted run results/history.
- Raw PCAP download/view as primary feature.
- User-supplied scripts/binaries/custom containers.
- Traffic to external arbitrary targets.
- Multi-node/distributed orchestration.
- Roles/admin panel/billing.
- Mobile-native application.
- AI-generated explanations.
- Advanced protocol tuning knobs (window sizes, max streams, header compression toggles, 0-RTT/migration controls).
- Mid-run stop after processing has started.
- Warmup phase as user-configurable feature.

## Constraints

- Runs on local machine: Windows + Docker Desktop (Linux container backend) or native Linux.
- Simulation traffic uses controlled in-platform endpoints only.
- Raw traces are not retained after successful normalization (normalized result is sufficient).
