---
name: review-and-integrate
description: Review a change against its cited DPP items and SDF standards, then integrate approved changes into a buildable main line.
version: 0.1.0
status: experimental
---

# Review and Integrate

## Description

Perform the SDF review gate for one change and, when approved, integrate it safely and verify the combined result.

## Purpose

Keep review objective and traceable, and ensure approved changes enter the main line without breaking combined behaviour, contracts or buildability.

## When to use

Use before merging any change, for solo self-review using the merge-ready checklist, or when integrating a set of approved changes.

## Required inputs

- Change set and Change Description with `WI-` and cited DPP IDs
- Approval requirements for the project profile
- [Review Standard](../../review-standard.md), adopted coding and security standards
- [Merge-Ready Checklist](../../merge-ready.md)
- Current main-line state, integration checks and baseline commands

## Execution procedure

1. Read the root `AGENTS.md`, the relevant `prompts/code-review.md` or `prompts/integration.md`, and the [Review Standard](../../review-standard.md).
2. Confirm the Change Description names the `WI-`, cited DPP IDs, verification evidence and deviations.
3. Review the change against Core review questions: DPP conformance, acceptance-criterion evidence, correctness, readability, security, tests, documentation, migrations, configuration and instrumentation.
4. Mark findings as blocking or suggestion with evidence. Route DPP ambiguities to an `EQ-`; do not settle them in review.
5. Record approved or changes requested. In solo profile, use a delayed self-review against [merge-ready](../../merge-ready.md) and record that choice.
6. For approved changes, inspect main-line state and integrate one work item at a time in dependency order.
7. Resolve conflicts without changing approved behaviour or contracts. Reconcile API, schema, migration, configuration and dependency effects.
8. Run combined integration checks required by the baseline and Definition of Done.
9. Update Implementation Plan statuses and record integration results, failures or new `EQ-` items.

## Applicable standards

- [Review Standard](../../review-standard.md)
- [Git Workflow](../../git-workflow.md)
- [Coding Conventions](../../coding-conventions.md)
- [Engineering Security Practices](../../engineering-security.md)
- [Configuration Management](../../configuration-management.md)

## Expected outputs

- Review verdict with blocking findings and suggestions, or approval record
- Integrated main line with approved changes, or a blocked status
- Updated Implementation Plan statuses
- Recorded integration results and any new `EQ-` or defect work item

## Validation criteria

- [ ] Every Core review question is addressed.
- [ ] Claimed acceptance criteria have evidence or a flagged gap.
- [ ] Required approvals are present; blocking comments are resolved.
- [ ] Main line builds and passes automated integration checks.
- [ ] Contracts, migrations, configuration and dependencies are reconciled.
- [ ] Work item statuses match actual integration state.
- [ ] DPP ambiguities are recorded as `EQ-`, not decided locally.

## References

- [AGENTS.md](../../AGENTS.md)
- [prompts/code-review.md](../../prompts/code-review.md)
- [prompts/integration.md](../../prompts/integration.md)
- [Review Standard](../../review-standard.md)
- [Merge-Ready Checklist](../../merge-ready.md)
- [Workflow Specification](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/02-workflow.md)
