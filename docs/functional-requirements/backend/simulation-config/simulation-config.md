# Simulation Configuration (`SIM`)

Defines the canonical scenario configuration model and server-side validation.

## Requirements

- `SIM-CFG-01` The system MUST accept a scenario configuration containing: scenario name, protocol (`HTTP/2` or `HTTP/3`), client slots (96), start mode (`burst` or `ramp_up`), network profile, and duration seconds.
- `SIM-CFG-02` The system MUST validate scenario configuration against the canonical JSON schema and reject invalid input with field-level validation errors.
- `SIM-CFG-03` The system MUST allow simulation duration values from 15 to 30 seconds inclusive, with default 15 seconds.
- `SIM-CLIENT-01` The system MUST represent the client mix as exactly 96 client slots, where each slot has type `light_api_poller`, `media_streamer`, `parallel_burst`, `heavy_payload`, or `not_active`.
- `SIM-CLIENT-02` The system MUST require at least 1 active client slot and MUST treat `not_active` slots as generating no traffic.
- `SIM-CLIENT-03` The system MUST use predetermined workload behavior per active client type: Light API Poller (small requests, 8 requests/client), Media Streamer (streamed medium response, 6 requests/client), Parallel Burst (concurrent small requests, 12 requests/client), Heavy Payload (large request/response bodies, 4 requests/client).
- `SIM-NET-01` The system MUST accept network profile parameters limited to latency (`0|30|100` ms), jitter (`0|10|50` ms), packet loss (`0|1|5|10` percent), and bandwidth limit (`none|1|10|50` Mbps).
- `SIM-NET-02` The system MUST apply the selected network profile symmetrically to the simulation path unless a future spec revision introduces directional profiles.
- `SIM-PROTO-01` The system MUST execute exactly one selected protocol (`HTTP/2` or `HTTP/3`) per run.

## Acceptance scenarios

| ID | Given | When | Then | Covers |
|---|---|---|---|---|
| `AC-SIM-CFG-01` | A config with 0 active clients | User submits run | System rejects config with validation error | `SIM-CLIENT-02`, `SIM-CFG-02` |
| `AC-SIM-CFG-02` | A config with duration 45 seconds | User submits run | System rejects config with validation error | `SIM-CFG-03` |
| `AC-SIM-CFG-03` | A valid config with mixed client types and HTTP/3 | User submits run | System accepts config and creates run | `SIM-CFG-01`, `SIM-CLIENT-01`, `SIM-PROTO-01` |

## Related

- [US-SIM-01](../../../product/user-stories/US-SIM-01.md)
- [Simulation config schema](../../../contracts/schemas/simulation-config.schema.json)
- [Simulation config mapping](../../../data-mappings/simulation-config.md)
