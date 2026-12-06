# Journey: Run Simulation

## Scope

End-to-end flow from sign-in to inspecting a completed simulation.

## Steps

1. **Sign in** — User authenticates via Google/GitHub OIDC (`US-AUTH-01`).
2. **Configure scenario** — User sets protocol, client mix, start mode, network profile, and duration (`US-SIM-01`).
3. **Save/import (optional)** — User saves scenario or imports a JSON artifact (`US-CFG-01`).
4. **Submit** — User submits run; system validates and enforces per-user active-run limit (`US-SIM-01`).
5. **Queue/running/processing** — User sees status; user may cancel only while queued (`US-SIM-01`).
6. **Inspect result** — User explores timeline, states, annotations, and metrics (`US-TIM-01`).
7. **Export/clean** — User exports result bundle or cleans client-side result (`US-CFG-01`).

## Key State Transitions

```text
no active run -> queued -> running -> processing -> completed
queued -> cancelled (user cancel, only before processing starts)
running/processing -> failed | timed_out
completed/failed/timed_out/cancelled -> no active run
```

## Related

- [US-AUTH-01](../user-stories/US-AUTH-01.md)
- [US-SIM-01](../user-stories/US-SIM-01.md)
- [US-TIM-01](../user-stories/US-TIM-01.md)
- [US-CFG-01](../user-stories/US-CFG-01.md)
- [Cross-cutting requirements](../../functional-requirements/cross-cutting.md)
