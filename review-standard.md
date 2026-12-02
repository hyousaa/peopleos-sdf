---
id: SDF-STD-review-standard
title: Review Standard
type: project-document
framework_type: standard
status: experimental
version: 0.1.0
sdf_version: 0.3.0
---

# Review Standard

**Purpose.** Define what a review checks, who reviews, and when a change may merge.

**Levels.** *Core* rules are established engineering practice: follow them unless a recorded reason says otherwise. *Recommended* rules are suggestions that suit most projects; they are not mandatory.

## Review Gate

A change merges only when: its [change description](illustrative/06-change-description-wi-008.md) is complete, automated checks pass, required reviewers approve, and blocking comments are resolved.

## What a Reviewer Checks

| # | Question | Level |
|---|---|---|
| 1 | Does the change implement what its cited DPP items say, and nothing that contradicts an ADR or business rule? | Core |
| 2 | Are the acceptance criteria it claims satisfied, with evidence? | Core |
| 3 | Is it correct, including error cases and edge cases? | Core |
| 4 | Is it readable and consistent with the [coding conventions](coding-conventions.md)? | Core |
| 5 | Does it follow the [engineering security practices](engineering-security.md) (input handling, secrets, access, data protection)? | Core |
| 6 | Are tests and documentation updated? | Core |
| 7 | Are migrations, configuration and instrumentation (`EVT-`, `MON-`) handled? | Core |
| 8 | Is it small enough to review properly? If not, ask to split it | Recommended |

## Reviewer and Author Conduct

Review the change, not the person. Mark comments as *blocking* or *suggestion*. The author responds to every comment. Disagreements about DPP content go to an `EQ-`, not a debate in review.

## Who Reviews

| Profile | Reviewer |
|---|---|
| Team | One reviewer other than the author; two for high-risk areas named in the DPP risk register |
| Solo | Self-review: wait before reviewing (at least a few hours), review the diff, not the editor, and tick the [merge-ready checklist](merge-ready.md). Record this choice in the Baseline Setup Record |

## Static Analysis

Use it where it exists for the language; treat findings like review comments. Do not make a specific tool mandatory.