# Personas

## Student

| Field | Value |
|---|---|
| Role | IT/software engineering student learning network protocols |
| Goal | Understand how HTTP/2 and HTTP/3 behave internally during real request/response flows |
| Needs | Clear visual timeline, plain-language explanations, RFC references, safe controlled environment |
| Frustrations | Raw packet captures are too low-level; specs are abstract; local setup is complex |
| Primary stories | `US-AUTH-01`, `US-SIM-01`, `US-TIM-01` |

## Developer

| Field | Value |
|---|---|
| Role | Software developer building or debugging HTTP clients/services |
| Goal | Inspect protocol behavior under specific network conditions and workload patterns |
| Needs | Configurable scenarios, reproducible runs, visible stream/flow-control/error behavior, exportable artifacts |
| Frustrations | Hard to reproduce protocol-level conditions and correlate them with mechanism explanations |
| Primary stories | `US-AUTH-01`, `US-SIM-01`, `US-CFG-01`, `US-TIM-01` |

## Educator (secondary)

| Field | Value |
|---|---|
| Role | Instructor/demo presenter |
| Goal | Demonstrate protocol differences and failure modes live |
| Needs | Saved scenarios, predictable runs, easy import/export, step-by-step timeline |
| Frustrations | Demo setup fragility and lack of visual explanation |
| Primary stories | `US-AUTH-01`, `US-CFG-01`, `US-SIM-01`, `US-TIM-01` |
