# Capture & Normalization (`CAP`)

Defines how protocol traces become the canonical timeline.

## Requirements

- `CAP-H2-01` The system MUST capture HTTP/2 frame/event data sufficient to reconstruct connection, stream, frame, flow-control, and error timeline events.
- `CAP-H3-01` The system MUST capture HTTP/3 and QUIC events using qlog as the primary structured source.
- `CAP-NORM-01` The system MUST normalize protocol-specific captures into a canonical timeline event schema with stable event IDs, timestamps, actor, connection/stream identifiers, event type, and protocol-specific attributes.
- `CAP-NORM-02` The system MUST derive per-client, server, and overall system state snapshots/markers needed by the timeline view from normalized events.
- `CAP-NORM-03` The system MUST preserve enough normalized data to explain flow control, multiplexing/stream progress, loss/retransmission indicators, and stream/connection errors when present.
- `CAP-SAN-01` The system MUST sanitize captured and derived data before persistence or return to the client by removing secrets, tokens, credentials, private keys/certificates, and unnecessary sensitive headers.
- `CAP-SAN-02` The system MUST NOT expose raw unsanitized traces to the frontend.
- `CAP-STORE-01` The system MUST NOT retain raw qlog/frame traces after successful normalization except transiently during processing.
- `CAP-STORE-02` The system MUST discard transient raw traces after normalization completes or fails.

## Related

- [Timeline event schema](../../../contracts/schemas/timeline-event.schema.json)
- [Timeline event mapping](../../../data-mappings/timeline-event.md)
- [ADR-0003](../../../architecture/decisions/ADR-0003-capture-normalization.md)
