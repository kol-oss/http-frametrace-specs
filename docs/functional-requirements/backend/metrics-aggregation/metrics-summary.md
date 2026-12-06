# Metrics Aggregation (`MET`)

Defines deterministic summary metrics for a completed run.

## Requirements

- `MET-SUM-01` The system MUST compute a summary metrics object for every completed run from normalized timeline events and run metadata.
- `MET-SUM-02` The system MUST include at least: total duration, protocol, active client count, total requests, completed requests, failed requests, total bytes transferred, streams opened, streams closed, stream errors, and flow-control events count.
- `MET-SUM-03` The system MUST include protocol-specific indicators when evidence exists: HTTP/2 HOL-blocking indicators and HTTP/3 QUIC loss/retransmission or independent-stream progress indicators.
- `MET-SUM-04` The system MUST expose metrics in the canonical metric summary schema.
- `MET-SUM-05` The system MUST NOT present metrics as a performance benchmark score or cross-run ranking.

## Related

- [Metric summary schema](../../../contracts/schemas/metric-summary.schema.json)
- [Metric summary mapping](../../../data-mappings/metric-summary.md)
