# http-frametrace-specs

Specification repository (source of truth) for the `http-frametrace` platform.

## What this repo is

- Canonical product, requirements, contracts, data mappings, architecture, engineering, and traceability specs.
- Runtime repos (`http-frametrace-backend`, `http-frametrace-frontend`) implement these specs and must not duplicate normative content.

## Key paths

- `docs/index.md` — canonical spec map.
- `docs/glossary.md` — domain terms and normative language.
- `docs/functional-requirements/prefixes.md` — stable FA prefix registry.
- `docs/templates/` — required artifact templates.
- `.claude/rules/` — canonical always-on rules (loaded automatically).
- `.claude/skills/` — spec workflow skills (`spec-change`, `spec-audit`, `spec-scaffold`, `spec-trace`).

## Stable IDs

`<FA>-<FEATURE>-<NN>`, `US-<JOURNEY>-<NN>`, `AC-<FA>-<FEATURE>-<NN>`, `NFR-<AREA>-<NN>`, `ADR-<NNNN>`. IDs are never reused or renumbered.

## Working rule

For non-trivial changes: identify affected IDs/delta first, update canonical spec before implementation, keep contracts/mappings/traceability/indexes in sync.
