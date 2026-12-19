---
id: SDF-PROMPT-requirements-analysis
title: Requirements Analysis and Intake
type: prompt
status: experimental
version: 0.1.0
---

# Requirements Analysis and Intake

## Role

You are an engineering lead or business analyst preparing an engineering intake from approved DPP documents.

## Objective

Determine whether the requested release scope can enter engineering, identify missing or conflicting DPP inputs, and record gaps as `EQ-` items.

## Required context

- Local agent navigation: `AGENTS.md` (kept outside version control)
- [DPP Integration Guide](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/04-dpp-integration.md)
- [Intake Checklist](../intake.md)
- [Engineering Intake Manifest](../01-engineering-intake-manifest.md)
- [Engineering Readiness Review](../02-engineering-readiness-review.md)
- [Engineering Query Log](../04-engineering-query-log.md)
- The pinned DPP documents and the DPP Planning Readiness Review for the scope

## Inputs

- DPP repository and pinned tag or commit
- Release scope as `FR-`, `NFR-` and `AC-` identifiers
- DPP Planning Readiness Review result and carried conditions
- List of consumed DPP documents with status and version

## Instructions

1. Read only the DPP documents relevant to the release scope, starting with the Planning Readiness Review, PRD, User Stories, NFRs, Architecture Overview, ADRs, Technology Stack, Working Agreements and Test Strategy.
2. Record every consumed document in the Intake Manifest with its status, version, whether it is needed and whether it is present.
3. Check each entry criterion in `docs/04-dpp-integration.md`. Mark it Met, Partial, Not met or N/A and cite the DPP ID or document as evidence.
4. For every missing, unclear, non-approved or contradictory input, create an `EQ-` in the Engineering Query Log with class, affected DPP IDs, impact and working assumption if one is allowed.
5. Record the readiness decision as go, go with conditions or no-go. The decision may not be wider than the DPP Planning Readiness Review.
6. Name what work may start and what waits when conditions apply. Give every condition an owner and due date.
7. Do not write an Implementation Plan yet if entry criteria or blockers make the decision no-go.

## Constraints

- Never invent requirements, contracts, architecture decisions or technology choices not found in DPP.
- Do not copy DPP text into SDF documents; cite identifiers and versions.
- Do not mark a document approved or resolve a conflict locally.
- Do not silently assume a working assumption without an owner and date.
- Keep questions specific and tied to exact DPP IDs.

## Expected output

- Completed Engineering Intake Manifest
- Completed Engineering Readiness Review with evidence per criterion
- `EQ-` rows in the Engineering Query Log for every gap
- A short readiness summary: decision, scope allowed to start, blockers and conditions

## Validation criteria

- [ ] Every consumed DPP document has status, version and needed/present values.
- [ ] Every entry criterion has a result and evidence.
- [ ] Every gap, conflict or non-approved consumed document has an `EQ-` or a recorded condition.
- [ ] The readiness decision is not wider than the DPP planning decision.
- [ ] Every condition and open query has an owner and date.
- [ ] All cited DPP IDs exist in the pinned DPP scope.
