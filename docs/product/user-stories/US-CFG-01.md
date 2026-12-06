## `US-CFG-01` — Manage scenarios and export/import artifacts

**Status:** Active
**Actor:** Developer / Educator
**Goal:** Save, reuse, import, export, and clean scenario/result artifacts.
**Value:** Supports repeatable demos and sharing without persisting server-side run history.
**Journey context:** Before and after [run-simulation](../journeys/run-simulation.md).
**Covers:** `CFG-SAVE-01`, `CFG-SAVE-02`, `CFG-EXPORT-01`, `CFG-IMPORT-01`, `CFG-CLEAN-01`
**Out of scope:** Server-side run history, collaborative sharing permissions.

### Narrative
A user saves a scenario configuration to their account for later reuse. They can export the current scenario as JSON. When a completed result is present, export includes config, timeline, and metrics. They can import a previously exported JSON to restore config and, when present, timeline/metrics for client-side viewing. They can clean the current client-side result.

### Acceptance signals
- Saved scenarios can be listed, loaded, renamed, and deleted.
- Export without result contains config only.
- Export with result contains config + timeline + metrics + metadata.
- Import validates schema and restores supported content.
- Clean removes current client-side result without deleting saved server-side scenario.

### Open questions
- None.
