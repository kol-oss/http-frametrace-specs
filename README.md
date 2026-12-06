# http-frametrace-specs

Source-of-truth specifications for the **http-frametrace** platform.

## Product Overview

`http-frametrace` is a web platform for learning HTTP/2 and HTTP/3 protocol internals through controlled, inspectable simulations. A signed-in user configures a scenario (protocol, client mix, network conditions, duration), submits a run, and explores a prepared timeline of protocol events with per-client, server, and overall system state views, metrics, and curated RFC-linked explanations.

The platform is educational: it shows how protocol mechanisms behave in a controlled environment. It is not a performance-benchmarking product, not a load-testing SaaS, and not a raw packet-analysis tool.

## Specification Repository Purpose

This repository is the single source of truth for:
- Product intent, scope, personas, user stories, and journeys
- Functional requirements with stable IDs
- Interface contracts (OpenAPI 3.1, JSON Schema)
- Data mappings (provenance, transformation, nullability)
- Architecture decisions (ADRs) and quality attributes (NFRs)
- Engineering standards (cross-repository only)
- Traceability links across layers

Code in `http-frametrace-backend` and `http-frametrace-frontend` implements this specification. The specification is not a description of current code.

## Architecture Summary

- **Frontend (React SPA):** sign-in, workspace configuration, run control, timeline/playback, annotations, account block, import/export/save.
- **Backend (Go):** OIDC auth/session, config validation, run ownership, queue/scheduler, Docker orchestration, `tc netem`, capture, sanitization, normalization, metrics, REST API.
- **Simulation runtime (Docker):** isolated per-run containers/networks on a Linux container host (Docker Desktop Linux VM on Windows, or native Linux). Environment destroyed on terminal run state.
- **Storage (reference):** PostgreSQL for users/saved scenarios/run records; Redis for queue/locks/ephemeral coordination.

## Specification Structure

```text
.claude/
├── agents/
│   └── spec-compliance-reviewer.md
├── rules/
│   ├── source-of-truth.md
│   ├── spec-change.md
│   ├── cross-repo-boundary.md
│   ├── missing-facts.md
│   ├── contract-and-data-mapping.md
│   └── response-format.md
└── skills/
    ├── spec-audit/SKILL.md
    ├── spec-change/SKILL.md
    ├── spec-scaffold/SKILL.md
    └── spec-trace/SKILL.md
docs/
├── index.md
├── glossary.md
├── product/
├── functional-requirements/
├── contracts/
├── data-mappings/
├── architecture/
├── engineering/
├── traceability/
└── templates/
```

## Contribution Workflow

1. Identify the specification delta and affected stable IDs.
2. Propose/update canonical spec first (Spec Change Proposal for non-trivial changes).
3. Implement against the current specification in the target runtime repository.
4. Review implementation for conformance to current spec.
5. Merge spec delta and implementation together (or spec first when implementation cannot ship immediately).
6. Update indexes, traceability, and derived views.

## Agent Rules

See [CLAUDE.md](CLAUDE.md) and `.claude/rules/` for the required rules governing specification changes.

## Links

- [Canonical spec map](docs/index.md)
- [Glossary](docs/glossary.md)
- [Templates](docs/templates/index.md)
- [Skills](.claude/skills/)
- [Agents](.claude/agents/)
