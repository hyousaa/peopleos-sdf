---
name: implement-work-item
description: Implement, verify and document one SDF work item or defect fix against its cited DPP identifiers.
version: 0.1.0
status: experimental
---

# Implement Work Item

## Description

Turn one planned or defect work item into a small, correct, verified change with a complete Change Description.

## Purpose

Provide a repeatable engineering loop for implementation that stays traceable to DPP requirements and respects adopted standards, while keeping changes reviewable.

## When to use

Use for a Feature, Enabling, Instrumentation, Security, Quality or Defect work item with a `WI-` identifier, or when fixing a defect under an urgent-fix procedure.

## Required inputs

- One `WI-` from the [Implementation Plan](../../03-implementation-plan.md) with type and cited DPP IDs
- Relevant DPP story, acceptance criteria, business rules, API/data contracts, UI design, NFRs and security requirements
- Adopted [coding conventions](../../coding-conventions.md) and baseline decisions
- Existing source, tests, configuration and check commands

## Execution procedure

1. Read the root `AGENTS.md`, the relevant `prompts/implementation.md` (or `debugging.md` for a defect), the work item and every cited DPP item.
2. Confirm the acceptance criteria and contracts. If unclear or contradictory, raise an `EQ-` in the [Engineering Query Log](../../04-engineering-query-log.md) before changing affected behaviour.
3. Inspect the relevant source and tests. Identify the smallest change that satisfies the cited items.
4. Implement behaviour, error handling and edge cases. For a defect, reproduce and identify the root cause before fixing.
5. Add or update tests for claimed acceptance criteria, failure paths and regression coverage. Follow the DPP Test Strategy for developer-level tests.
6. Update documentation, migrations, configuration and instrumentation affected by the change.
7. Run the project's formatting, linting, type checks, tests and relevant build checks. Record results as evidence.
8. Complete the [Change Description](https://github.com/RakhaYandra/sdf/blob/dc904a6/templates/change-description.md) with `WI-`, DPP IDs, what changed, verification, deviations/queries and reviewer notes.

## Applicable standards

- [Coding Conventions](../../coding-conventions.md)
- [Engineering Security Practices](../../engineering-security.md)
- [Configuration Management](../../configuration-management.md)
- [Engineering Documentation](../../engineering-documentation.md)
- [Review Standard](../../review-standard.md)

## Expected outputs

- A focused code, test and configuration change for one work item
- Updated tests and affected documentation
- Complete Change Description with verification evidence
- New or updated `EQ-` entries when ambiguity or conflicts were found

## Validation criteria

- [ ] The change implements the cited DPP items and contradicts no ADR or business rule.
- [ ] Claimed acceptance criteria have test or recorded evidence.
- [ ] Error and edge cases are handled.
- [ ] Relevant automated checks pass and evidence is recorded.
- [ ] Tests, documentation, migrations, configuration and instrumentation are updated.
- [ ] No unrelated changes, secrets or weakened checks are present.
- [ ] The Change Description names the `WI-` and DPP IDs.

## References

- [AGENTS.md](../../AGENTS.md)
- [prompts/implementation.md](../../prompts/implementation.md)
- [prompts/debugging.md](../../prompts/debugging.md)
- [Change Description template](https://github.com/RakhaYandra/sdf/blob/dc904a6/templates/change-description.md)
- [Workflow Specification](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/02-workflow.md)
- [Merge-Ready Checklist](../../merge-ready.md)
