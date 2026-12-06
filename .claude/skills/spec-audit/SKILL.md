---
name: spec-audit
description: Verify implementation or spec conformance against canonical specifications and report evidence.
---

# /spec-audit

## Purpose
Verify conformance to the specification.

## Inputs
- Scope: whole spec repo, one or more runtime repos, a specific file, module, Functional Area, or specific IDs.

## Required behavior
1. Resolve scope and list specifications in scope.
2. When a file/module argument is provided, audit only that scope and the specs it claims to implement; report missing traceability if the scope cannot be mapped to IDs.
3. Check every applicable specification in scope. For each spec, report `Satisfied`, `Not satisfied`, `Partially satisfied`, or `Manual review`.
4. For `Satisfied` or `Partially satisfied`, cite evidence: implementing file/module, test, contract check, or command result.
5. For `Not satisfied` or `Manual review`, cite missing/conflicting evidence and canonical spec ID.
6. Do not guess. Use `Manual review` when evidence is insufficient.

## Output
- Spec Verification Report using [spec-verification-report.md](../../../docs/templates/spec-verification-report.md).
- The findings table must include every specification in scope, not only failures.
