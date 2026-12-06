# Data Mapping: Simulation Config

Maps scenario configuration fields.

| Canonical field | Type / required | Source | Transformation | Nullability / fallback | Spec IDs | Notes |
|---|---|---|---|---|---|---|
| `schema_version` | string, required | Frontend/export constant | Set to `1.0` | Not null | `CFG-EXPORT-01`, `SIM-CFG-02` | Schema version |
| `name` | string, required | User input | Trim whitespace | Not null; default `Simulation #1` on new workspace | `CFG-FORM-01` | Display/export name |
| `protocol` | enum, required | User selection | As-is | Not null | `SIM-PROTO-01` | `http2` or `http3` |
| `duration_seconds` | integer, required | User selection | Parse int | Default 15 | `SIM-CFG-03` | Range 15-30 |
| `start_mode` | enum, required | User selection | As-is | Not null | `SIM-CFG-01` | `burst` or `ramp_up` |
| `clients[]` | array[96], required | Client grid UI | Build 96 slot objects in slot order 1..96 | Not null | `SIM-CLIENT-01`, `CFG-FORM-02` | Exactly 96 slots |
| `clients[].slot` | integer, required | Grid position | 1-based index | Not null | `SIM-CLIENT-01` | Stable slot identity |
| `clients[].type` | enum, required | User selection per slot | As-is | Not null | `SIM-CLIENT-01`, `SIM-CLIENT-03` | 5 allowed types |
| `network.latency_ms` | enum int, required | User selection | Parse int | Not null | `SIM-NET-01` | 0/30/100 |
| `network.jitter_ms` | enum int, required | User selection | Parse int | Not null | `SIM-NET-01` | 0/10/50 |
| `network.loss_percent` | enum number, required | User selection | Parse number | Not null | `SIM-NET-01` | 0/1/5/10 |
| `network.bandwidth_mbps` | enum string/int, required | User selection | Map `No limit` to `none` | Not null | `SIM-NET-01` | `none|1|10|50` |

## Exclusions

- No user-supplied target host/URL, shell command, container image, or certificate material is mapped (excluded by `SIM-VAL-02`).
