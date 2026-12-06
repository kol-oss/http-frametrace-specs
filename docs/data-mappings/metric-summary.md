# Data Mapping: Metric Summary

Maps aggregated run metrics.

| Canonical field | Type / required | Source | Transformation | Nullability / fallback | Spec IDs | Notes |
|---|---|---|---|---|---|---|
| `schema_version` | string, required | Backend constant | Set to `1.0` | Not null | `MET-SUM-04` | |
| `protocol` | enum, required | Run config | Copy | Not null | `MET-SUM-01` | |
| `duration_ms` | integer, required | Run start/end timestamps | `ended_at-started_at` in ms | Not null | `MET-SUM-02` | |
| `active_client_count` | integer, required | Scenario config | Count slots where type != not_active | Not null | `SIM-CLIENT-02`, `MET-SUM-02` | |
| `total_requests` | integer, required | Workload plan + execution counters | Sum planned/executed requests | Not null | `MET-SUM-02` | Deterministic by profile |
| `completed_requests` | integer, required | Normalized response events | Count successful completions | Not null | `MET-SUM-02` | |
| `failed_requests` | integer, required | Normalized error events | Count failed requests | Not null | `MET-SUM-02` | |
| `total_bytes` | integer, required | Request/response size counters | Sum transferred bytes | Not null | `MET-SUM-02` | |
| `streams_opened` | integer, required | Stream open events | Count | Not null | `MET-SUM-02` | |
| `streams_closed` | integer, required | Stream close events | Count | Not null | `MET-SUM-02` | |
| `stream_errors` | integer, required | Error/reset events | Count | Not null | `MET-SUM-02` | |
| `flow_control_events` | integer, required | WINDOW_UPDATE/flow-control events | Count | Not null | `MET-SUM-02` | |
| `hol_blocking_events` | integer, nullable | Derived H2 blocking analysis | Count evidenced HOL-blocking intervals/events | Null when not applicable (HTTP/3) | `MET-SUM-03` | HTTP/2 only |
| `quic_loss_retransmit_events` | integer, nullable | qlog loss/retransmit events | Count evidenced events | Null when not applicable (HTTP/2) | `MET-SUM-03` | HTTP/3 only |
