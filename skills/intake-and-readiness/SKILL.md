---
name: intake-and-readiness
description: Pin DPP inputs, verify SDF entry criteria, record gaps as EQ items and decide whether engineering may start.
version: 0.1.0
status: experimental
---

# Intake and Readiness

## Description

Prepare the SDF engineering intake from approved DPP documents, check entry criteria, register consumed inputs and record the readiness decision.

## Purpose

Make the boundary between DPP planning and SDF engineering explicit: pin exactly which DPP version and release scope engineering will use, identify gaps, and decide what work may start.

## When to use

Use at the start of engineering for a release scope, when a controlled DPP change moves the pin, or when checking whether a project is ready for implementation.

## Required inputs

- DPP repository and immutable tag or commit
- Release scope as DPP `FR-`, `NFR-` and `AC-` IDs
- DPP Planning Readiness Review result and carried conditions
- Consumed DPP documents with status and version
- Project profile and Engineering Intake Manifest location

## Execution procedure

1. Read the root `AGENTS.md`, `prompts/requirements-analysis.md`, [DPP Integration Guide](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/04-dpp-integration.md) and [Intake Checklist](../../intake.md).
2. Record the DPP repository, pinned tag or commit, date, project manifest and DPP profile in the [Engineering Intake Manifest](../../01-engineering-intake-manifest.md).
3. Register every applicable consumed document with status, version, needed/present values and notes.
4. Evaluate each SDF entry criterion with evidence. Do not mark a criterion Met without a cited DPP ID or document.
5. Raise an `EQ-` in the [Engineering Query Log](../../04-engineering-query-log.md) for every missing, ambiguous, non-approved or contradictory input. State class, affected DPP IDs, impact and working assumption if allowed.
6. Record the readiness decision in the [Engineering Readiness Review](../../02-engineering-readiness-review.md) if the profile requires it, or at the end of the manifest. The decision may not be wider than the DPP Planning Readiness Review.
7. Name which work may start and which work waits when conditions apply; assign owners and dates.

## Applicable standards

- [docs/04-dpp-integration.md](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/04-dpp-integration.md)
- [docs/03-boundaries.md](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/03-boundaries.md)
- [docs/06-profiles.md](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/06-profiles.md)

## Expected outputs

- Completed Engineering Intake Manifest
- Completed Engineering Readiness Review or recorded decision
- `EQ-` rows for every gap, conflict or non-approved consumed document
- A readiness summary with allowed scope, blockers, owners and due dates

## Validation criteria

- [ ] DPP version is pinned to a tag or commit.
- [ ] Every consumed document has status, version and needed/present values.
- [ ] Every entry criterion has a result and evidence.
- [ ] Every gap has an `EQ-` or recorded condition with owner and date.
- [ ] The readiness decision is not wider than the DPP planning decision.
- [ ] `scripts/sdf-check --project` passes for the intake documents.

## References

- [AGENTS.md](../../AGENTS.md)
- [prompts/AGENTS.md](../../prompts/AGENTS.md)
- [Intake Checklist](../../intake.md)
- [Engineering Intake Manifest template](../../01-engineering-intake-manifest.md)
- [Engineering Readiness Review template](../../02-engineering-readiness-review.md)
- [Engineering Query Log template](../../04-engineering-query-log.md)
