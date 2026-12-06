# Documentation Index

Canonical map of the `http-frametrace` specification system.

## Specification Architecture

This repository follows the modular specification architecture defined in [`SPECS.md`](../../SPECS.md). The specification is the single source of truth; code implements the specification.

## Layers and Locations

| Layer | Question Answered | Location | Normative |
|---|---|---|---|
| Product intent | Why does this product exist, for whom, and what is in scope? | `docs/product/` | Partly (goals, scope) |
| User stories & journeys | What does an actor want to achieve end to end? | `docs/product/user-stories/`, `docs/product/journeys/` | Narrative, links to normative requirements |
| Functional requirements | What must the system do, observably? | `docs/functional-requirements/` | Yes |
| Interface contracts | What exact API/message shape is exchanged? | `docs/contracts/` | Yes |
| Data mappings | Where does each field come from and how is it transformed? | `docs/data-mappings/` | Yes |
| Architecture & quality | What structural and quality constraints apply? | `docs/architecture/` | Yes |
| Engineering standards | How must code be written and enforced? | `docs/engineering/` | Yes (cross-repo policy) |
| Traceability | How do layers connect? | `docs/traceability/` | Derived index |
| Templates | What format must artifacts use? | `docs/templates/` | Yes (format) |
| Skills | What repeatable workflows exist? | `.claude/skills/<name>/SKILL.md` | Yes (workflow) |

## Section Index

### Product
- [Product index](product/index.md)
- [Vision](product/vision.md)
- [Scope](product/scope.md)
- [Personas](product/personas.md)
- [User stories index](product/user-stories/index.md)
- [US-SIM-01 Configure and run simulation](product/user-stories/US-SIM-01.md)
- [US-TIM-01 Explore timeline](product/user-stories/US-TIM-01.md)
- [US-AUTH-01 Sign in](product/user-stories/US-AUTH-01.md)
- [US-CFG-01 Manage scenarios and exports](product/user-stories/US-CFG-01.md)
- [Journeys index](product/journeys/index.md)
- [Run simulation journey](product/journeys/run-simulation.md)

### Functional Requirements
- [Functional requirements index](functional-requirements/index.md)
- [Prefix registry](functional-requirements/prefixes.md)
- [Cross-cutting requirements](functional-requirements/cross-cutting.md)
- [Backend FR index](functional-requirements/backend/index.md)
- [Frontend FR index](functional-requirements/frontend/index.md)
- [AUTH — Authentication](functional-requirements/backend/auth/index.md)
- [SIM — Simulation Configuration](functional-requirements/backend/simulation-config/index.md)
- [JOB — Run Lifecycle & Queue](functional-requirements/backend/job-management/index.md)
- [DOC — Docker Orchestration & Netem](functional-requirements/backend/docker-orchestration/index.md)
- [CAP — Capture & Normalization](functional-requirements/backend/log-capture/index.md)
- [MET — Metrics Aggregation](functional-requirements/backend/metrics-aggregation/index.md)
- [ANN — Educational Annotations](functional-requirements/backend/annotations/index.md)
- [CFG — Workspace & Scenario Management](functional-requirements/frontend/configuration/index.md)
- [TIM — Timeline Visualization](functional-requirements/frontend/timeline/index.md)

### Contracts
- [Contracts index](contracts/index.md)
- [Contract policy](contracts/policy.md)
- [OpenAPI](contracts/openapi.yaml)
- [Simulation config schema](contracts/schemas/simulation-config.schema.json)
- [Simulation run schema](contracts/schemas/simulation-run.schema.json)
- [Timeline event schema](contracts/schemas/timeline-event.schema.json)
- [Metric summary schema](contracts/schemas/metric-summary.schema.json)
- [Export bundle schema](contracts/schemas/export-bundle.schema.json)

### Data Mappings
- [Data mappings index](data-mappings/index.md)
- [Simulation config mapping](data-mappings/simulation-config.md)
- [Simulation run mapping](data-mappings/simulation-run.md)
- [Timeline event mapping](data-mappings/timeline-event.md)
- [Metric summary mapping](data-mappings/metric-summary.md)

### Architecture
- [Architecture index](architecture/index.md)
- [Overview](architecture/overview.md)
- [Quality attributes](architecture/quality-attributes.md)
- [Data flows](architecture/data-flows.md)
- [ADR index](architecture/decisions/index.md)

### Engineering
- [Engineering index](engineering/index.md)
- [API conventions](engineering/api-conventions.md)
- [Security and privacy](engineering/security-and-privacy.md)
- [Testing strategy](engineering/testing-strategy.md)

### Traceability
- [Traceability index](traceability/index.md)
- [Traceability matrix](traceability/matrix.md)

### Templates
- [Templates index](templates/index.md)

### Skills
- [spec-change](../.claude/skills/spec-change/SKILL.md)
- [spec-audit](../.claude/skills/spec-audit/SKILL.md)
- [spec-scaffold](../.claude/skills/spec-scaffold/SKILL.md)
- [spec-trace](../.claude/skills/spec-trace/SKILL.md)
