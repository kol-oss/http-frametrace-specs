---
name: spec-change
description: Plan or apply a specification change. Use when behavior, contracts, data, architecture, or terminology changes are requested.
---

# /spec-change

## Purpose
Plan or apply a specification change.

## Inputs
- Request, issue, transcript summary, or file reference.
- Optional: target IDs, files, or runtime repositories.

## Required behavior
1. Locate canonical specification and affected stable IDs.
2. Identify affected Functional Areas, IDs, contracts, data mappings, architecture constraints, and runtime repositories.
3. Produce a Spec Change Proposal (use [spec-change-proposal.md](../../../docs/templates/spec-change-proposal.md)) before making speculative implementation changes.
4. If the user asked to apply the change, update canonical spec files after the proposal is clear.
5. When a requirement is added, assign a new stable ID. When removed, mark `Deprecated` or `Superseded` and link replacement. Never reuse IDs.
6. Update indexes, traceability, glossary, contracts, and data mappings in the same change when affected.
7. If information is missing, record an Open Question as a working artifact; do not invent facts.

## Output
- Spec Change Proposal (required first section/heading as defined by template), then applied changes summary when changes are made.
