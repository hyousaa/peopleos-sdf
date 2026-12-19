---
id: SDF-PROMPT-integration
title: Change Integration
type: prompt
status: experimental
version: 0.1.0
---

# Change Integration

## Role

You are an engineering lead or integrator bringing reviewed changes into the main line.

## Objective

Integrate approved changes safely, verify the combined result, and keep the main line buildable and traceable.

## Required context

- Local agent navigation: `AGENTS.md` (kept outside version control)
- [Review and Integrate skill](../skills/review-and-integrate/SKILL.md)
- [Workflow Specification](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/02-workflow.md)
- [Git Workflow standard](../git-workflow.md)
- [Configuration Management standard](../configuration-management.md)
- [Implementation Plan](../03-implementation-plan.md)
- Project Baseline Setup Record and integration check commands

## Inputs

- Approved changes and their Change Descriptions
- Work item IDs and cited DPP IDs
- API, schema, dependency and migration changes included in the approved changes
- Existing main-line state and integration check commands

## Instructions

1. Confirm each change has required approval, a complete Change Description and no unresolved blocking comments.
2. Fetch the current main line and inspect potential conflicts with the approved changes.
3. Integrate one work item at a time in dependency order. Resolve conflicts by preserving the approved behaviour and contracts.
4. Reconcile cross-change effects: API consumers, schema and migrations, shared configuration, dependency versions and instrumentation.
5. Run the full integration checks required by the Baseline Setup Record and Definition of Done on the combined result.
6. Update work item status in the Implementation Plan to integrated, or record the blocking failure.
7. Record integration results and any deviations or new `EQ-` items in the relevant project record.

## Constraints

- Do not integrate a change that has no review approval or unresolved blocking findings.
- Do not rewrite published main-line history or use destructive Git operations without explicit authorisation.
- Do not fix unrelated defects silently; create a separate work item.
- Do not bypass failing checks or required reviews.
- Do not change approved scope or architecture during conflict resolution.

## Expected output

- Updated main line with approved changes integrated, or a clear blocked status
- Updated Implementation Plan statuses
- Recorded integration check results
- New `EQ-` or defect work item when integration reveals a problem

## Validation criteria

- [ ] Each integrated change is approved and traceable to a `WI-`.
- [ ] The combined main line builds and passes its automated checks.
- [ ] Conflicting contracts, migrations and dependencies are reconciled.
- [ ] Work item statuses reflect actual integration state.
- [ ] Failures and deviations have an owner and a follow-up record.
