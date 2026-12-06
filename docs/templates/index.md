# Templates

Required templates for specification artifacts.

## Contents

| Template | Purpose | Used by |
|---|---|---|
| [Spec Change Proposal](spec-change-proposal.md) | Propose a specification delta before implementation | `/spec-change` |
| [Spec Verification Report](spec-verification-report.md) | Report conformance of scope against specifications | `/spec-audit` |
| [Requirement Feature Page](requirement-feature-page.md) | Create a functional requirement page | `/spec-scaffold` |
| [User Story / Journey](user-story-journey.md) | Create a user story or journey artifact | `/spec-scaffold` |
| [ADR](adr.md) | Record an architecture decision | `/spec-scaffold` |
| [Open Question](open-question.md) | Record a missing fact or conflict (working artifact only) | `/spec-scaffold` |

## Usage Rules

- Templates are mandatory output formats for their respective artifacts.
- When a skill produces one of these artifacts, the response must follow the template.
- Required sections must be present in defined order.
- Optional sections are omitted only when empty; do not replace them with filler.
- Use stable IDs for all cross-references.
- Follow normative language (MUST/SHOULD/MAY) per [glossary](../glossary.md).
