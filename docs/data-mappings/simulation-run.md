# Data Mapping: Simulation Run

Maps run record fields.

| Canonical field | Type / required | Source | Transformation | Nullability / fallback | Spec IDs | Notes |
|---|---|---|---|---|---|---|
| `run_id` | string, required | Backend run service | Generate unique ID | Not null | `JOB-RUN-01` | Opaque ID |
| `owner_user_id` | string, required | Authenticated session | Copy user ID | Not null | `AUTH-USER-02`, `AUTH-OWN-01` | Ownership key |
| `status` | enum, required | Run state machine | State transition | Not null | `JOB-RUN-01` | Canonical states only |
| `protocol` | enum, required | Validated config | Copy `config.protocol` | Not null | `SIM-PROTO-01` | Denormalized for list/status |
| `created_at` | datetime, required | Backend clock | ISO-8601 UTC | Not null | `JOB-RUN-01` | Submission time |
| `started_at` | datetime, nullable | Scheduler/worker | Set when execution starts | Null until running | `JOB-RUN-01` | |
| `ended_at` | datetime, nullable | Worker/finalizer | Set on terminal state | Null until terminal | `JOB-RUN-01` | |
| `queue_position` | integer, nullable | Queue service | Compute current FIFO position | Null when not queued | `JOB-STATUS-01` | Informational |
| `error.code` | string, conditional | Failure/cancel/timeout handler | Sanitized code | Null when no error | `DOC-NETEM-02`, `JOB-RUN-07` | No internal secrets |
| `error.message` | string, conditional | Failure/cancel/timeout handler | Sanitized user-safe message | Null when no error | `CAP-SAN-01` | No raw traces |
| `config` | object, required | Submitted validated config | Store canonical config | Not null | `SIM-CFG-02` | Full scenario snapshot |
