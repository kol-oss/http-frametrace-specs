# Functional Requirements

Normative functional requirements for `http-frametrace`.

## Normative Language

This specification uses RFC 2119-style keywords as defined in [glossary](../glossary.md): **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, **MAY**.

## Contents

| Area | Prefix | Scope | Status |
|---|---|---|---|
| [Prefixes](prefixes.md) | — | Prefix registry | Active |
| [Cross-cutting](cross-cutting.md) | AUTH/NFR refs | Auth, ownership, isolation, sanitization, validation | Active |
| [Backend](backend/index.md) | SIM/JOB/DOC/CAP/MET/ANN/AUTH | Server-side behavior | Active |
| [Frontend](frontend/index.md) | CFG/TIM | Workspace UI behavior | Active |

## Rules

- One requirement per bullet, one observable rule per requirement.
- IDs are stable and never reused.
- Functional requirements link to contracts/data mappings; they do not duplicate payload schemas or field transformations.

## Related

- [Product scope](../product/scope.md)
- [Contracts](../contracts/index.md)
- [Traceability matrix](../traceability/matrix.md)
