## `US-TIM-01` — Explore timeline and protocol explanations

**Status:** Active
**Actor:** Student / Developer
**Goal:** Inspect what happened during a simulation over time and understand why.
**Value:** Turns protocol traces into an educational, explainable view.
**Journey context:** Post-run analysis in [run-simulation](../journeys/run-simulation.md).
**Covers:** `TIM-VIEW-01`, `TIM-VIEW-02`, `TIM-SCRUB-01`, `TIM-STATE-01`, `TIM-STATE-02`, `ANN-EVT-01`, `ANN-EVT-02`, `MET-SUM-01`, `CFG-EXPORT-01`
**Out of scope:** Raw PCAP analysis, AI-generated explanations.

### Narrative
After a run completes, the user sees a timeline and metrics summary. They scrub or step through events and observe client, server, and overall system state at the selected point. For visible events, the UI shows curated explanations and RFC references.

### Acceptance signals
- User can move backward/forward through events and see state changes.
- User can see per-client, server, and overall state for the selected point.
- Event explanations include protocol reason and RFC reference.
- User can export the completed result as JSON.

### Open questions
- None.
