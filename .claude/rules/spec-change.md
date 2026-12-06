# Spec Change Rule

- Before changing behavior, contracts, data, architecture constraints, or terminology, locate the canonical specification and affected stable IDs.
- If the specification does not cover the requested change, propose the specification delta first (use `docs/templates/spec-change-proposal.md`).
- Do not implement or describe implementation as decided before the spec delta is clear.
- If code, tests, contract, or data mapping conflicts with the specification, do not fix it silently. Report the conflict and state options: update spec, update implementation, or split the work.
- When a requirement is added, assign a new stable ID. When removed, mark `Deprecated` or `Superseded` and link the replacement. Never reuse IDs.
- Update indexes, traceability, glossary, contract, and data mapping in the same change when affected.

## Workflow

1. Capture input.
2. Identify specification delta and affected IDs/files.
3. Update canonical spec first (Spec Change Proposal for non-trivial changes).
4. Create implementation task only when delta is clear.
5. Implement against current spec.
6. Review for conformance to current spec.
7. Merge spec delta and implementation together (or spec first).
8. Update indexes, traceability, and derived views.
