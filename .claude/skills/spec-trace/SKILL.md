---
name: spec-trace
description: Show traceability chain for a requirement, story, contract, field, file, or module.
---

# /spec-trace

## Purpose
Show traceability for a requirement, story, contract, field, file, or module.

## Inputs
- Stable ID, file path, module name, or keyword.

## Required behavior
1. Resolve the input to canonical spec artifact(s).
2. Return the linked chain where it exists: story -> functional requirement -> contract -> data mapping -> architecture/NFR -> tests/code locations.
3. Mark missing links explicitly as `Missing`.
4. Do not invent links or evidence.

## Output
- A concise trace report containing:
  - Input
  - Resolved artifact(s)
  - Trace chain
  - Missing links
  - Evidence/paths
