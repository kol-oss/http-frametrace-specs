# Functional Area Prefix Registry

| Prefix | Functional Area | Tier | Owner | Status | Notes |
|---|---|---|---|---|---|
| `AUTH` | Authentication and session/ownership | backend | Backend | Active | OIDC, session, resource ownership |
| `SIM` | Simulation configuration and validation | backend | Backend | Active | Scenario model and validation rules |
| `JOB` | Run lifecycle and queue | backend | Backend | Active | Per-user limit, global capacity, FIFO queue |
| `DOC` | Docker orchestration and network emulation | backend | Backend | Active | Containers, netem, cleanup |
| `CAP` | Capture, sanitization, normalization | backend | Backend | Active | qlog/frame trace to canonical events |
| `MET` | Metrics aggregation | backend | Backend | Active | Deterministic run summaries |
| `ANN` | Educational annotations | backend | Backend | Active | Curated event explanations + RFC refs |
| `CFG` | Workspace and scenario management | frontend | Frontend | Active | Config UI, save/import/export/clean |
| `TIM` | Timeline visualization | frontend | Frontend | Active | Playback, state views, annotations display |
| `NFR` | Non-functional requirements | cross-cutting | Architecture | Active | Quality attributes in architecture docs |

Rules:
- Prefixes are unique and stable.
- New prefixes require registry update before use.
