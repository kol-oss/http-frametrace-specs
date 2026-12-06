# Quality Attributes

| ID | Attribute | Scenario | Metric | Target | Measurement | Owner |
|---|---|---|---|---|---|---|
| `NFR-SEC-01` | Security | Unauthenticated request to protected resource | Access control result | 100% protected endpoints reject unauthenticated access | API integration tests | Backend |
| `NFR-SEC-02` | Security | Run output contains sensitive fields | Sanitization coverage | 0 unsanitized secrets/tokens/private keys/raw sensitive headers in results | Sanitization unit tests + fixture scans | Backend |
| `NFR-ISO-01` | Isolation | User submits run | Resource ownership/isolation | 100% runs/scenarios accessible only by owner; per-run Docker network | API tests + runtime inspection | Backend |
| `NFR-REL-01` | Reliability | Run completes/fails/times out/cancelled | Cleanup success | 100% terminal runs trigger cleanup attempt; no orphaned run resources after reconciliation | Integration tests + startup reconciliation logs | Backend |
| `NFR-REL-02` | Reliability | Backend restarts during active run | State consistency | Active run records reconciled to terminal/error state within startup reconciliation window | Restart integration test | Backend |
| `NFR-PERF-01` | Performance | Average machine (8 GB RAM, 4 cores), default config | Concurrent runs without scheduler overload | Default global concurrency 2; queue preserves FIFO order | Load/smoke test on reference machine | Backend |
| `NFR-PERF-02` | Usability/perf | Timeline with completed run | UI interaction | Step/scrub updates selected event state within 200 ms for normalized result up to 10,000 events | Frontend performance test | Frontend |
| `NFR-USE-01` | Usability | User inspects selected event | Educational completeness | 100% supported event types have curated explanation + RFC reference | Annotation coverage test | Product/Backend |
| `NFR-PORT-01` | Portability | Local deployment | Supported hosts | Runs on Windows + Docker Desktop and native Linux | Manual/demo verification checklist | Platform |
| `NFR-OBS-01` | Observability | Run lifecycle transitions | Log completeness | Every state transition logged with run_id, user_id (opaque), timestamp, outcome | Log inspection tests | Backend |
