# Educational Annotations (`ANN`)

Defines curated educational annotation behavior.

## Requirements

- `ANN-EVT-01` The system MUST provide curated annotations for supported timeline event types describing what happened and why it happened.
- `ANN-EVT-02` Each annotation MUST include at least one RFC reference (URL or RFC identifier with section) relevant to the event/mechanism.
- `ANN-EVT-03` The system MUST use static curated annotation content; it MUST NOT generate explanations using AI at runtime.
- `ANN-EVT-04` The system MUST cover, at minimum, event types for connection/handshake, stream lifecycle, headers/data transfer, flow control, loss/retransmission or HOL-blocking indicators, settings, and stream/connection errors where applicable to the selected protocol.
- `ANN-EVT-05` The system MUST return annotation content in a stable, schema-defined form linked to timeline event types.

## Related

- [US-TIM-01](../../../product/user-stories/US-TIM-01.md)
- [ADR-0008](../../../architecture/decisions/ADR-0008-educational-annotations.md)
