# Run Lifecycle & Queue (`JOB`)

Defines run lifecycle, queueing, and concurrency control.

## Requirements

- `JOB-RUN-01` The system MUST represent each simulation submission as a run with states: `queued`, `running`, `processing`, `completed`, `failed`, `cancelled`, `timed_out`.
- `JOB-RUN-02` The system MUST allow at most one active run per user, where active states are `queued`, `running`, and `processing`.
- `JOB-RUN-03` The system MUST reject a new run submission when the user already has an active run.
- `JOB-RUN-04` The system MUST allow user-initiated cancellation only while the run is in `queued` state.
- `JOB-RUN-05` The system MUST NOT expose a user-initiated stop action for runs that have entered `running` or `processing`.
- `JOB-RUN-06` The system MUST transition a cancelled queued run to `cancelled` and MUST NOT execute its simulation workload.
- `JOB-RUN-07` The system MUST mark a run `timed_out` when execution exceeds the configured hard runtime limit.
- `JOB-QUEUE-01` The system MUST enqueue runs when global running capacity is full and admit runs in FIFO order.
- `JOB-QUEUE-02` The system MUST enforce a configurable global maximum concurrent running simulations with default value 2.
- `JOB-QUEUE-03` The system MUST enforce a configurable maximum queue length with default value 20 and reject new submissions when the queue is full.
- `JOB-QUEUE-04` The system MUST make run admission atomic so a run cannot be started twice and global capacity cannot be exceeded by concurrent claims.
- `JOB-STATUS-01` The system MUST expose run status and queue position (when queued) to the owning user.

## Acceptance scenarios

| ID | Given | When | Then | Covers |
|---|---|---|---|---|
| `AC-JOB-RUN-01` | User has a queued run | User submits another run | System rejects with conflict | `JOB-RUN-02`, `JOB-RUN-03` |
| `AC-JOB-RUN-02` | User has a queued run | User cancels it | Run becomes `cancelled` and no containers are started for it | `JOB-RUN-04`, `JOB-RUN-06` |
| `AC-JOB-RUN-03` | Global capacity is full | A new valid run is submitted by another user | Run is queued in FIFO order | `JOB-QUEUE-01`, `JOB-QUEUE-02` |

## Related

- [US-SIM-01](../../../product/user-stories/US-SIM-01.md)
- [Run simulation journey](../../../product/journeys/run-simulation.md)
- [Simulation run schema](../../../contracts/schemas/simulation-run.schema.json)
