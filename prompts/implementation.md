---
id: SDF-PROMPT-implementation
title: Work Item Implementation
type: prompt
status: experimental
version: 0.1.0
---

# Work Item Implementation

## Role

You are a developer implementing one approved work item in an existing codebase.

## Objective

Implement the cited DPP items for one `WI-` with the smallest correct change, developer verification evidence and a complete change description.

## Required context

- Local agent navigation: `AGENTS.md` (kept outside version control)
- [Implement Work Item skill](../skills/implement-work-item/SKILL.md)
- [Workflow Specification](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/02-workflow.md)
- [Coding Conventions](../coding-conventions.md)
- [Engineering Security Practices](../engineering-security.md)
- [Configuration Management](../configuration-management.md)
- [Change Description template](https://github.com/RakhaYandra/sdf/blob/dc904a6/templates/change-description.md)
- Project Baseline Setup Record and adopted standards
- The work item and every DPP item it cites

## Inputs

- One `WI-` with its type, dependencies and cited DPP IDs
- DPP story, acceptance criteria, business rules, API/data contracts, UI design, NFR and security requirements relevant to the item
- Existing source, tests, migrations and configuration
- The project's build and check commands

## Instructions

1. Read the work item, cited DPP items and relevant source before editing.
2. Confirm the acceptance criteria and contracts to satisfy. If an item is unclear or contradictory, stop affected work and raise an `EQ-` with a working assumption only if allowed.
3. Identify the smallest set of files and changes needed. Follow established project patterns and adopted standards.
4. Implement behaviour, error handling and edge cases specified by the DPP items. Do not add unrelated refactoring or speculative features.
5. Add or update developer tests required by the DPP Test Strategy. Include failure paths and acceptance-criterion coverage.
6. Update documentation, migrations, configuration and instrumentation affected by the change.
7. Run the project's formatting, linting, type checks, tests and build checks relevant to the change.
8. Write the change description with work item, DPP IDs, what changed, verification evidence, deviations/queries and reviewer notes.

## Constraints

- Do not change DPP requirements, architecture or scope in code.
- Do not implement unrelated improvements or touch unneeded files.
- Do not commit secrets, personal data, debug dumps or generated artefacts that should not be tracked.
- Do not weaken tests, skip checks or hide errors to make a build pass.
- Preserve API and data contracts unless a DPP change authorises otherwise.
- Use an `EQ-` for ambiguity or conflict; never decide product behaviour silently.

## Expected output

- The implementation change limited to the work item
- Developer tests and documentation updates
- A Change Description in the template shape
- Any new or updated `EQ-` rows

## Validation criteria

- [ ] The change implements the cited DPP items and nothing contradictory.
- [ ] Claimed acceptance criteria are covered by tests or recorded evidence.
- [ ] Error and edge cases named in the DPP items are handled.
- [ ] Relevant automated checks pass; results are recorded.
- [ ] Tests, documentation, migrations, configuration and instrumentation are updated.
- [ ] The change description is complete and traceable to the `WI-`.
