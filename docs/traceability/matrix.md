# Traceability Matrix

| Story | Functional requirements | Contracts | Data mappings | Architecture / NFR | Tests (expected) |
|---|---|---|---|---|---|
| `US-AUTH-01` | `AUTH-SESSION-01..04`, `AUTH-USER-01..02`, `AUTH-OWN-01..02` | `openapi.yaml` (`/auth/*`, `/me`) | `simulation-run.md` (owner) | `ADR-0005`, `NFR-SEC-01`, `ENG-SEC-01..03` | OIDC callback/session tests, protected endpoint tests |
| `US-SIM-01` | `SIM-CFG-01..03`, `SIM-CLIENT-01..03`, `SIM-NET-01..02`, `SIM-PROTO-01`, `SIM-VAL-01..02`, `JOB-RUN-01..07`, `JOB-QUEUE-01..04`, `JOB-STATUS-01`, `DOC-LIFE-01..05`, `DOC-NETEM-01..03` | `openapi.yaml` (`/runs*`), `simulation-config.schema.json`, `simulation-run.schema.json` | `simulation-config.md`, `simulation-run.md` | `ADR-0002`, `ADR-0004`, `ADR-0007`, `NFR-ISO-01`, `NFR-REL-01..02`, `NFR-PERF-01` | Config validation tests, state machine tests, queue/concurrency tests, Docker cleanup tests |
| `US-TIM-01` | `CAP-H2-01`, `CAP-H3-01`, `CAP-NORM-01..03`, `CAP-SAN-01..02`, `CAP-STORE-01..02`, `MET-SUM-01..05`, `ANN-EVT-01..05`, `TIM-VIEW-01..03`, `TIM-SCRUB-01..03`, `TIM-STATE-01..03` | `openapi.yaml` (`/runs/{id}/result`), `timeline-event.schema.json`, `metric-summary.schema.json` | `timeline-event.md`, `metric-summary.md` | `ADR-0003`, `ADR-0006`, `ADR-0008`, `NFR-SEC-02`, `NFR-PERF-02`, `NFR-USE-01` | Normalization fixtures, sanitization tests, metrics tests, annotation coverage tests, timeline UI tests |
| `US-CFG-01` | `CFG-WS-01..02`, `CFG-FORM-01..04`, `CFG-CTRL-01..04`, `CFG-SAVE-01..02`, `CFG-EXPORT-01..02`, `CFG-IMPORT-01..03`, `CFG-CLEAN-01..02`, `AUTH-OWN-01` | `openapi.yaml` (`/scenarios*`), `simulation-config.schema.json`, `export-bundle.schema.json` | `simulation-config.md` | `ADR-0001`, `NFR-SEC-01`, `NFR-PERF-02` | Scenario CRUD tests, export/import schema tests, UI clean/export tests |

## Notes

- Test column lists expected evidence; runtime repositories own executable tests.
- No persistent open-question backlog is maintained by project decision.
