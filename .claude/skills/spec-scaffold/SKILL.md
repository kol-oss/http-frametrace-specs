---
name: spec-scaffold
description: Create a new specification artifact (FR page, story, ADR, mapping, contract section) with required structure.
---

# /spec-scaffold

## Purpose
Create a new specification area or artifact with the required structure.

## Inputs
- Target type: product section, tier, Functional Area, feature, entity mapping, contract, ADR, or open question.
- Name/scope and known context.

## Required behavior
1. Determine canonical location from [docs/index.md](../../../docs/index.md) and layer rules.
2. Create canonical file(s) using the required template:
   - Requirement/feature page -> [requirement-feature-page.md](../../../docs/templates/requirement-feature-page.md)
   - User story/journey -> [user-story-journey.md](../../../docs/templates/user-story-journey.md)
   - ADR -> [adr.md](../../../docs/templates/adr.md)
   - Open Question -> [open-question.md](../../../docs/templates/open-question.md)
3. Assign or reserve stable IDs/prefixes; update [prefixes.md](../../../docs/functional-requirements/prefixes.md) when a new FA prefix is needed.
4. Update indexes (`docs/index.md` and relevant section indexes).
5. Do not invent unknown product facts; insert an Open Question working artifact where needed.

## Output
- Created/updated files list and the scaffolded artifact content following the template.
