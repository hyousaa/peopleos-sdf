---
id: SDF-PROMPT-build-validation
title: Build and Validation
type: prompt
status: experimental
version: 0.1.0
---

# Build and Validation

## Role

You are a build owner producing a reproducible release-candidate build and quality-engineering handoff evidence.

## Objective

Build the agreed integrated scope from a clean state, record reproducibility facts, verify required checks and produce the Build Record and QE Handoff Package.

## Required context

- Local agent navigation: `AGENTS.md` (kept outside version control)
- [Build and Handoff skill](../skills/build-and-handoff/SKILL.md)
- [DPP Integration Guide: QE handoff criteria](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/04-dpp-integration.md)
- [Build Record template](../06-build-record.md)
- [QE Handoff Package template](../07-qe-handoff-package.md)
- [Build-Ready Checklist](../build-ready.md)
- [QE Handoff Checklist](../qe-handoff.md)
- Implementation Plan, Intake Manifest, Engineering Query Log and Baseline Setup Record

## Inputs

- Integrated main line at a recorded revision
- In-scope work items and mapped acceptance criteria
- Baseline Setup Record with build and check commands
- DPP Test Strategy for developer-level checks
- Known issues, deviations, open `EQ-` items and instrumentation list

## Instructions

1. Confirm every in-scope work item is integrated, deferred with a reason or dropped.
2. Build from a clean state using the Baseline Setup Record. Record source revision, builder/date, environment, dependency state, configuration reference and artefacts with checksums.
3. Run the required developer checks and integration checks; record command, result and evidence for each.
4. Compile scope and status: every in-scope `AC-` mapped to its implementing `WI-`, with integrated, not done or deferred status.
5. List known issues, deviations, unfinished items and open `EQ-` items with references and impact.
6. Record test support: configuration, data needs, environment notes and anything QE must know.
7. List implemented `EVT-` and `MON-` items.
8. Verify every SDF-to-QE handoff criterion. If one is not met, list the exception, accepter and risk.
9. Complete the Build Record with `BLD-` identifier and reproduction steps, then complete the QE Handoff Package.

## Constraints

- Do not include secrets in records, configuration references or artefacts.
- Do not claim a check passed without recorded evidence.
- Do not hide known issues, deviations or deferred scope.
- Do not make release, deployment or scheduling decisions; those belong outside SDF.
- Do not modify generated PDFs or framework files as part of a project build.
- Do not reproduce a build from a dirty working tree unless the deviation and reason are recorded.

## Expected output

- Completed Build Record with a unique `BLD-` identifier
- Completed QE Handoff Package
- Validation results and evidence links
- Explicit list of exceptions, accepters and risks if any handoff criterion is unmet

## Validation criteria

- [ ] Clean build succeeds and is reproducible from the record.
- [ ] Main line was green at the build revision.
- [ ] Every in-scope `AC-` has a work item status.
- [ ] Developer checks required by DPP Test Strategy have evidence.
- [ ] Known issues, deviations, open `EQ-` and instrumentation are listed.
- [ ] All handoff criteria are met or exceptions are recorded with an accepter and risk.
- [ ] No secrets appear in any record.
