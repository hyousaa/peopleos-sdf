---
name: build-and-handoff
description: Produce a reproducible SDF release-candidate build, record BLD facts and assemble the QE handoff package with evidence.
version: 0.1.0
status: experimental
---

# Build and Handoff

## Description

Build the integrated release scope from a clean state, record reproducibility facts and prepare the evidence quality engineering needs to test it.

## Purpose

Make every handoff reproducible and auditable: tie the build to a source revision, verify required checks, show scope coverage and disclose known issues and open queries.

## When to use

Use when the integrated scope is complete for a release candidate and a build must be handed to quality engineering.

## Required inputs

- Integrated main line at a recorded revision
- Implementation Plan, Intake Manifest, Engineering Query Log and Baseline Setup Record
- In-scope acceptance criteria and work item statuses
- DPP Test Strategy for developer-level check requirements
- Known issues, deviations, open `EQ-` items and implemented instrumentation

## Execution procedure

1. Read the root `AGENTS.md`, `prompts/build-validation.md`, [Build-Ready Checklist](../../build-ready.md) and [QE Handoff Checklist](../../qe-handoff.md).
2. Confirm every in-scope work item is integrated, deferred with a reason or dropped.
3. Build from a clean state per the Baseline Setup Record. Record `BLD-` ID, source revision, date/builder, environment, dependency state, configuration reference, artefacts and checksums in the [Build Record](../../06-build-record.md).
4. Run required developer and integration checks; record each command, result and evidence.
5. Compile the coverage table: every in-scope `AC-` mapped to its implementing `WI-` and status.
6. List known issues, deviations, unfinished scope and open `EQ-` items with references and impact.
7. Record test support, configuration, data needs, environment notes and the implemented `EVT-`/`MON-` items in the [QE Handoff Package](../../07-qe-handoff-package.md).
8. Verify every SDF-to-QE handoff criterion. Record any unmet criterion with exception, accepter and risk.

## Applicable standards

- [Configuration Management](../../configuration-management.md)
- [Engineering Documentation](../../engineering-documentation.md)
- [Engineering Security Practices](../../engineering-security.md)
- [Git Workflow](../../git-workflow.md)

## Expected outputs

- Completed Build Record with `BLD-` identifier and reproduction steps
- Completed QE Handoff Package
- Recorded check results and evidence
- Explicit exceptions, accepters and risks when criteria are unmet

## Validation criteria

- [ ] Clean build succeeds and is reproducible from the record.
- [ ] Source revision, dependency state, environment and artefacts are recorded.
- [ ] Main line was green at the build revision.
- [ ] Every in-scope `AC-` has a work item status.
- [ ] Developer-level check requirements from the DPP Test Strategy have evidence.
- [ ] Known issues, deviations, open `EQ-` and instrumentation are listed.
- [ ] All handoff criteria are met or exceptions are recorded with accepter and risk.
- [ ] No secrets appear in records or artefacts.

## References

- [AGENTS.md](../../AGENTS.md)
- [prompts/build-validation.md](../../prompts/build-validation.md)
- [DPP Integration Guide: QE handoff criteria](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/04-dpp-integration.md)
- [Build Record template](../../06-build-record.md)
- [QE Handoff Package template](../../07-qe-handoff-package.md)
- [Build-Ready Checklist](../../build-ready.md)
- [QE Handoff Checklist](../../qe-handoff.md)
