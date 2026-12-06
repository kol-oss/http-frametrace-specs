## `US-SIM-01` — Configure and run a simulation

**Status:** Active
**Actor:** Student / Developer
**Goal:** Configure an HTTP/2 or HTTP/3 scenario and run it in a controlled environment.
**Value:** Enables learning protocol behavior under selected workload and network conditions.
**Journey context:** Core flow in [run-simulation](../journeys/run-simulation.md).
**Covers:** `SIM-CFG-01`, `SIM-CFG-02`, `SIM-CFG-03`, `SIM-CLIENT-01`, `SIM-CLIENT-02`, `SIM-NET-01`, `JOB-RUN-01`, `JOB-RUN-02`, `JOB-RUN-03`, `JOB-QUEUE-01`, `JOB-QUEUE-02`, `DOC-LIFE-01`, `DOC-NETEM-01`, `CFG-FORM-01`, `CFG-CTRL-01`
**Out of scope:** Side-by-side comparison, mid-run stop after processing starts, external traffic targets.

### Narrative
The user configures protocol, client mix, start mode, network profile, and duration. They submit the run. The system validates the config, enforces one-active-run-per-user, queues or starts execution based on global capacity, runs the simulation in an isolated environment, and reports status until a completed or terminal result is available.

### Acceptance signals
- Invalid config is rejected with clear validation errors.
- User cannot submit a second active run.
- User can cancel a queued run before processing starts.
- Completed run produces a timeline and metrics ready for inspection.

### Open questions
- None.
