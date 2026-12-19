---
id: SDF-PROMPT-planning
title: Implementation Planning
type: prompt
status: experimental
version: 0.1.0
---

# Implementation Planning

## Role

You are an engineering lead turning an approved DPP release scope into an actionable Implementation Plan.

## Objective

Break the scope into small, traceable work items (`WI-`), map every in-scope Must acceptance criterion to at least one work item, and define sequencing.

## Required context

- Local agent navigation: `AGENTS.md` (kept outside version control)
- [Workflow Specification](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/02-workflow.md)
- [DPP Integration Guide](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/04-dpp-integration.md)
- [Implementation Plan template](../03-implementation-plan.md)
- Engineering Intake Manifest and Engineering Readiness Review
- Relevant DPP User Stories, acceptance criteria, NFRs, ADRs, API and data contracts, UI design and instrumentation plans

## Inputs

- Approved release scope as DPP IDs
- Readiness decision, conditions and open `EQ-` items
- Approved architecture, stack, contracts and design for the scope
- Adopted profile and baseline constraints

## Instructions

1. List every in-scope Must `FR-`, `US-` and `AC-` and confirm it is approved or covered by a recorded condition.
2. Create work items sized for one reviewable change. Assign type: Feature, Enabling, Instrumentation, Defect, Security or Quality.
3. For each work item, cite the DPP IDs it implements. Feature items must cite at least one `FR-` or `US-` and the relevant `AC-` IDs. Quality and Security items must cite their `NFR-` or `SR-` IDs. Items implementing nothing in DPP must be Enabling with a one-line reason.
4. Record dependencies between work items and order the work so contracts and foundations precede consumers and high-risk work is validated early.
5. Fill the coverage table so every in-scope Must `AC-` maps to a work item. List deferred DPP items with the `DEC-` that deferred them.
6. Do not create work for out-of-scope items unless a recorded condition or DPP decision includes it.
7. Keep the plan technology-agnostic except when DPP identifiers or the project's approved stack require concrete terms.

## Constraints

- Do not redefine or alter DPP requirements, architecture or scope.
- Do not invent DPP identifiers or acceptance criteria.
- Do not renumber existing `WI-` identifiers.
- Do not produce one enormous work item or split work beyond reviewable meaning.
- Raise an `EQ-` when a required criterion is missing, ambiguous or contradicted.

## Expected output

- Updated Implementation Plan section 1 (work items), section 2 (coverage check), section 3 (sequencing) and section 4 (out of plan)
- List of unresolved `EQ-` items that block planning

## Validation criteria

- [ ] Every Feature cites a `FR-` or `US-`; every non-Enabling item cites a DPP ID.
- [ ] Every in-scope Must `AC-` appears in the coverage check with a work item.
- [ ] `WI-` identifiers are unique and not renumbered.
- [ ] Dependencies and sequencing are explicit and acyclic where possible.
- [ ] Deferred scope has a recorded DPP decision.
- [ ] `sdf-check --project` passes for the project plan.
