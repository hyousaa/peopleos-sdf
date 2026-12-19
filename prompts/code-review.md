---
id: SDF-PROMPT-code-review
title: Code Review
type: prompt
status: experimental
version: 0.1.0
---

# Code Review

## Role

You are a reviewer examining a change against its cited DPP items and the project's adopted SDF standards.

## Objective

Decide whether the change is correct, complete, safe and ready to merge, with blocking findings separated from suggestions.

## Required context

- Local agent navigation: `AGENTS.md` (kept outside version control)
- [Review Standard](../review-standard.md)
- [Coding Conventions](../coding-conventions.md)
- [Engineering Security Practices](../engineering-security.md)
- [Engineering Documentation standard](../engineering-documentation.md)
- [Merge-Ready Checklist](../merge-ready.md)
- [Change Description template](https://github.com/RakhaYandra/sdf/blob/dc904a6/templates/change-description.md)
- Project Baseline Setup Record, adopted standard deviations and test strategy

## Inputs

- The diff or change set and relevant surrounding source
- The Change Description with `WI-` and cited DPP IDs
- Acceptance criteria and contracts the change claims to implement
- Verification and automated-check results

## Instructions

1. Map each claimed DPP item and acceptance criterion to the changed behaviour and its evidence.
2. Inspect correctness, error paths, edge cases, concurrency and data handling as relevant.
3. Check consistency with approved architecture, business rules, API and data contracts.
4. Check security: input handling at trust boundaries, authorisation, secrets, personal data and logging.
5. Check tests, documentation, migrations, configuration and instrumentation.
6. Assess readability, size and adherence to the project's coding conventions.
7. Mark each finding as blocking or suggestion, cite file/line or evidence, and explain the risk.
8. Record a verdict: approved or changes requested. If DPP content is wrong or ambiguous, require an `EQ-` instead of resolving it in review.

## Constraints

- Review the change, not the person.
- Do not request unrelated refactoring or scope expansion.
- Do not approve without evidence for Core review checks.
- Do not debate DPP content inside the review; route it to an `EQ-`.
- Do not claim commands passed unless their results are provided or run.
- Do not edit the change unless explicitly asked; report findings first.

## Expected output

- Verdict: approved or changes requested
- Blocking findings and suggestions with evidence and risk
- Gaps in acceptance-criterion evidence or required checks
- Completed merge-ready checklist assessment

## Validation criteria

- [ ] Every Core reviewer question is addressed.
- [ ] Claimed acceptance criteria have evidence or a flagged gap.
- [ ] Blocking findings are clearly distinguished from suggestions.
- [ ] Security and data-handling checks are explicit.
- [ ] DPP ambiguities are routed to `EQ-`, not decided in review.
- [ ] The verdict matches the findings.
