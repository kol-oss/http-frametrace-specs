# Timeline Visualization (`TIM`)

Defines how completed simulation results are explored.

## Requirements

- `TIM-VIEW-01` The system MUST display a timeline for a completed simulation result using normalized timeline events.
- `TIM-VIEW-02` The system MUST display summary metrics alongside the timeline.
- `TIM-VIEW-03` The system MUST display curated annotations for the selected event/type including explanation text and RFC reference(s).
- `TIM-SCRUB-01` The system MUST allow the user to select a time point/event by scrubbing the timeline.
- `TIM-SCRUB-02` The system MUST allow the user to step forward and backward through events.
- `TIM-SCRUB-03` The system MUST allow the user to jump to the start and end of the timeline.
- `TIM-STATE-01` The system MUST show per-client state, server state, and overall system state for the selected time point/event.
- `TIM-STATE-02` The overall system state MUST present educationally relevant derived conditions when evidence exists (including flow-control blockage and HTTP/2 HOL-blocking impact vs HTTP/3 independent stream progress).
- `TIM-STATE-03` The system MUST indicate when a state/indicator is not available for the selected protocol or event.

## Acceptance scenarios

| ID | Given | When | Then | Covers |
|---|---|---|---|---|
| `AC-TIM-SCRUB-01` | A completed result is loaded | User steps forward then backward | Selected event and state views update consistently | `TIM-SCRUB-02`, `TIM-STATE-01` |
| `AC-TIM-STATE-01` | A completed HTTP/2 run with loss-induced blocking evidence | User selects affected event | Overall state explains blocking impact | `TIM-STATE-02`, `ANN-EVT-01` |

## Related

- [US-TIM-01](../../../product/user-stories/US-TIM-01.md)
- [Timeline event schema](../../../contracts/schemas/timeline-event.schema.json)
- [Educational annotations](../../backend/annotations/educational-annotations.md)
