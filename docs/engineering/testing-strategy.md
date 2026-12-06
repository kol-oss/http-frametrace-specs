# Testing Strategy

## Required Test Levels

| Level | Scope | Minimum expectation |
|---|---|---|
| Unit | Config validation, state machine, normalization, sanitization, metrics, annotation mapping | Required for all core logic |
| Contract | OpenAPI/schema conformance | Required for API endpoints and export/import schemas |
| Integration | DB/Redis queue behavior, Docker orchestration with test doubles or real Docker in CI where available | Required for run lifecycle and cleanup |
| End-to-end | Sign-in mock/real provider sandbox, configure -> submit -> result -> export/import | Required for main journey smoke path |
| Manual | Docker Desktop Windows run, timeline UX inspection | Required before release/demo |

## Minimum Required Checks

- `ENG-TEST-01` Scenario schema validation tests MUST cover valid/invalid boundary cases.
- `ENG-TEST-02` Run state machine tests MUST cover allowed/forbidden transitions, including cancel-only-while-queued.
- `ENG-TEST-03` Sanitization tests MUST prove removal of secrets/tokens/private keys/sensitive headers.
- `ENG-TEST-04` Normalization tests MUST map HTTP/2 and HTTP/3 sample captures to canonical timeline events.
- `ENG-TEST-05` Queue/concurrency tests MUST prove per-user limit and global max concurrent runs.
- `ENG-TEST-06` Cleanup tests MUST prove teardown on success/failure/timeout/cancel.
- `ENG-TEST-07` Frontend tests MUST cover config form validation, run controls, timeline stepping, and import/export/clean behavior.
