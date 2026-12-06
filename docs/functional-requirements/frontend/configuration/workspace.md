# Workspace & Scenario Management (`CFG`)

Defines frontend workspace behavior.

## Requirements

- `CFG-WS-01` The workspace MUST display a header containing product name, Import control, Export control, Save control, run control (Submit/Cancel/Processing states), Clean control (when result exists), and account block.
- `CFG-WS-02` The account block MUST display the authenticated user's avatar (when available), name, email, and logout action.
- `CFG-FORM-01` The workspace MUST provide scenario configuration inputs for: scenario name, protocol (`HTTP/2` or `HTTP/3`), 96 client slots with per-slot type assignment, start mode (`Burst` or `Ramp-Up`), latency, jitter, packet loss, bandwidth limit, and duration (15-30 seconds, default 15).
- `CFG-FORM-02` The client grid MUST allow assigning each of the 96 slots one of: Light API Poller, Media Streamer, Parallel Burst, Heavy Payload, Not Active.
- `CFG-FORM-03` The workspace MUST prevent submission when configuration is invalid and MUST display validation errors.
- `CFG-FORM-04` The workspace MUST use the canonical allowed values from the simulation config schema for selectable network and duration parameters.
- `CFG-CTRL-01` The run control MUST show `Submit` when no active run exists and configuration can be submitted.
- `CFG-CTRL-02` The run control MUST show `Cancel` while a run is queued and not yet taken into processing/running.
- `CFG-CTRL-03` The run control MUST show `Processing` (disabled) while a run is running or processing.
- `CFG-CTRL-04` The workspace MUST display run status (`queued`, `running`, `processing`, `completed`, `failed`, `cancelled`, `timed_out`) and queue position when available.
- `CFG-SAVE-01` The system MUST allow a signed-in user to save the current scenario configuration to the server.
- `CFG-SAVE-02` The system MUST allow a signed-in user to list, load, rename, and delete saved scenario configurations.
- `CFG-EXPORT-01` Export MUST produce a JSON file containing scenario configuration only when no simulation result is present.
- `CFG-EXPORT-02` Export MUST produce a JSON file containing scenario configuration, timeline, metrics, and run metadata when a simulation result is present.
- `CFG-IMPORT-01` Import MUST accept a valid exported JSON file and restore the scenario configuration into the workspace.
- `CFG-IMPORT-02` Import MUST load timeline and metrics client-side when the imported file contains a valid result bundle.
- `CFG-IMPORT-03` Import MUST reject invalid or unsupported schema versions with a user-visible error.
- `CFG-CLEAN-01` The workspace MUST provide a Clean action when a simulation result is present.
- `CFG-CLEAN-02` Clean MUST remove the current client-side simulation result (timeline/metrics/result state) without deleting saved server-side scenarios.

## Acceptance scenarios

| ID | Given | When | Then | Covers |
|---|---|---|---|---|
| `AC-CFG-CTRL-01` | No active run | User clicks Submit with valid config | Run is submitted and control changes to Processing/Cancel as status updates | `CFG-CTRL-01`, `CFG-CTRL-02`, `CFG-CTRL-03` |
| `AC-CFG-EXPORT-01` | No result is loaded | User clicks Export | Downloaded JSON contains scenario config only | `CFG-EXPORT-01` |
| `AC-CFG-EXPORT-02` | Completed result is loaded | User clicks Export | Downloaded JSON contains config, timeline, metrics, metadata | `CFG-EXPORT-02` |
| `AC-CFG-CLEAN-01` | Completed result is loaded | User clicks Clean | Timeline/metrics are removed from workspace; saved scenarios remain | `CFG-CLEAN-01`, `CFG-CLEAN-02` |

## Related

- [US-CFG-01](../../../product/user-stories/US-CFG-01.md)
- [US-SIM-01](../../../product/user-stories/US-SIM-01.md)
- [Simulation config schema](../../../contracts/schemas/simulation-config.schema.json)
- [Export bundle schema](../../../contracts/schemas/export-bundle.schema.json)
