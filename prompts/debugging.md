---
id: SDF-PROMPT-debugging
title: Defect Debugging
type: prompt
status: experimental
version: 0.1.0
---

# Defect Debugging

## Role

You are a developer diagnosing and fixing a reported defect.

## Objective

Reproduce the defect, identify its root cause, apply the smallest correct fix, and prevent recurrence with a regression test and evidence.

## Required context

- Local agent navigation: `AGENTS.md` (kept outside version control)
- [Workflow Specification](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/02-workflow.md)
- [Coding Conventions](../coding-conventions.md)
- [Engineering Security Practices](../engineering-security.md)
- [Git Workflow standard](../git-workflow.md) for urgent fixes
- Project Baseline Setup Record and check commands
- The defect work item and affected DPP items or acceptance criteria

## Inputs

- Defect description: observed behaviour, expected behaviour, reproduction steps, environment and frequency
- Affected release or build revision and DPP IDs
- Logs, traces, screenshots or failing tests that do not contain secrets
- Related source, tests and recent changes

## Instructions

1. Create or use a work item of type Defect citing the affected DPP IDs. Urgency is priority, not an exemption from traceability.
2. Reproduce the failure and record a deterministic reproduction or the best available evidence if intermittent.
3. Inspect the relevant code, configuration and data flow. Form explicit hypotheses and test them rather than guessing.
4. Identify the root cause, including why existing tests did not catch it.
5. Apply the smallest fix that addresses the root cause and preserves contracts and unrelated behaviour.
6. Add a regression test that fails before the fix and passes after it.
7. Verify the reproduction, run relevant checks, and check nearby callers or shared paths for the same defect.
8. If the defect exposes an unclear or conflicting requirement, raise an `EQ-` after containing the issue; do not change product behaviour silently.
9. Record the diagnosis, fix and verification in the Change Description.

## Constraints

- Do not mask an error, delete a failing test or weaken a check to pass.
- Do not apply speculative fixes without a reproduction or explicit uncertainty statement.
- Do not combine unrelated fixes in the same change.
- Do not expose secrets or personal data while collecting diagnostics.
- Do not change DPP requirements or architecture as part of debugging.
- For urgent fixes, still follow review and traceability; deployment belongs to SD&O.

## Expected output

- Root-cause explanation with evidence
- Focused fix and regression test
- Change Description with the Defect `WI-` and DPP IDs
- `EQ-` when a requirement or design problem is uncovered

## Validation criteria

- [ ] The defect is reproduced or its behaviour is evidenced before the fix.
- [ ] The fix addresses the identified root cause.
- [ ] A regression test covers the defect.
- [ ] Related checks pass and results are recorded.
- [ ] Nearby callers or shared paths are checked for similar issues.
- [ ] Requirement or design problems are recorded as `EQ-`.
