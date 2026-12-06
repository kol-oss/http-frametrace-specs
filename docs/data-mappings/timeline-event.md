# Data Mapping: Timeline Event

Maps normalized timeline events used by UI and metrics.

| Canonical field | Type / required | Source | Transformation | Nullability / fallback | Spec IDs | Notes |
|---|---|---|---|---|---|---|
| `event_id` | string, required | Normalizer | Generate stable per-run sequence/event ID | Not null | `CAP-NORM-01` | Unique within run |
| `ts_ms` | integer, required | qlog timestamp / frame trace timestamp | Normalize to milliseconds from run start | Not null | `CAP-NORM-01` | Monotonic display order uses ts + sequence |
| `protocol` | enum, required | Run config | Copy | Not null | `SIM-PROTO-01` | `http2` or `http3` |
| `actor` | enum, required | Event source | Map to `client`/`server`/`system` | Not null | `CAP-NORM-01` | |
| `client_slot` | integer, nullable | Client identity mapping | Map container/client to slot 1..96 | Null for server/system events | `SIM-CLIENT-01` | |
| `connection_id` | string, nullable | Trace connection identifier | Normalize to opaque string | Null when not applicable | `CAP-NORM-01` | Sanitized |
| `stream_id` | integer, nullable | HTTP/2 or HTTP/3 stream id | Copy numeric ID | Null when not stream-scoped | `CAP-NORM-03` | |
| `event_type` | string, required | Protocol event classifier | Map raw event to canonical type | Not null | `CAP-NORM-01`, `ANN-EVT-01` | Stable taxonomy |
| `summary` | string, required | Normalizer | Human-readable short summary | Not null | `TIM-VIEW-01` | Sanitized |
| `details` | object, required | Protocol-specific fields | Whitelist selected fields; drop sensitive/raw values | Empty object fallback | `CAP-SAN-01`, `CAP-NORM-03` | No secrets/raw payloads |
| `state.per_client` | object, required | State reducer | Derive per-client state snapshot at event | Empty object when unknown | `TIM-STATE-01` | UI-facing state |
| `state.server` | object, required | State reducer | Derive server state snapshot at event | Empty object when unknown | `TIM-STATE-01` | |
| `state.overall` | object, required | State reducer | Derive overall/system state | Empty object when unknown | `TIM-STATE-01`, `TIM-STATE-02` | Includes blockage/hol indicators when evidenced |
| `annotation` | object, required | Annotation catalog lookup by `event_type`/protocol | Attach curated annotation | Not null; fallback generic "no annotation" MUST NOT occur for supported types | `ANN-EVT-01`, `ANN-EVT-05` | Static curated content |

## Exclusions

- Raw qlog/frame trace lines, private keys, certificates, auth tokens, cookies, and raw IP addresses are excluded from canonical events (`CAP-SAN-01`, `CAP-STORE-01`).
