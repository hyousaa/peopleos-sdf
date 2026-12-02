---
id: SDF-STD-git-workflow
title: Git Workflow
type: project-document
framework_type: standard
status: experimental
version: 0.1.0
sdf_version: 0.3.0
---

# Git Workflow

**Purpose.** Make every change small, traceable to a work item, reviewed and integrated into a main line that is always buildable. The principles hold for any version-control host; the commands are yours to choose.

**Levels.** *Core* rules are established engineering practice: follow them unless a recorded reason says otherwise. *Recommended* rules are suggestions that suit most projects; they are not mandatory.

## Rules

| # | Rule | Level |
|---|---|---|
| 1 | One work item per change; one logical change per commit set | Core |
| 2 | Work on a short-lived branch; do not commit directly to the main line | Core |
| 3 | Name the work item in the branch name or change description (for example `wi-002-booking-guard`) | Core |
| 4 | Every change is reviewed before merge per the [Review standard](review-standard.md) | Core |
| 5 | The main line always builds and passes its automated checks; a broken main line is fixed first | Core |
| 6 | Commit messages say what and why in plain language and cite the work item | Core |
| 7 | History of the main line is not rewritten after publication | Core |
| 8 | Integrate small changes often to keep branches short-lived | Recommended |
| 9 | Use a tag or equivalent marker for every build handed to QE (`BLD-` in the tag) | Recommended |
| 10 | Protect the main line with host settings (required checks, required review) where the host allows | Recommended |

## Urgent Fixes (Hotfix)

An urgent fix to an already built or deployed release may shorten the loop but never skips it.

1. Create a work item of type **Defect** with the DPP IDs affected; urgency is a priority, not an exemption from traceability.
2. Branch from the revision that was released, make the smallest change that fixes the defect, and keep the change description complete.
3. Review is still required. If no second reviewer is available, a solo self-review is allowed only for the fix itself, and the change is reviewed again within the agreed time afterwards (record the deadline in the change description).
4. Integrate into the main line as well, so the fix is not lost. Produce a new build with its own `BLD-` record.
5. If the fix reveals a requirement or design problem, raise an `EQ-` afterwards; do not decide it in the fix.
6. Record what happened and what would prevent a recurrence in the next retrospective.

Deployment of the fix belongs to Software Delivery & Operations.

## Decide and Record (Baseline Setup Record)

Repository layout (one repository or several), branching model (short-lived branches off the main line is the default; use a longer-lived release branch only if parallel releases require it), merge style, how hot fixes are handled, how DPP documents are referenced from code repositories.

## Solo Adaptation

Branch and merge even when alone: it leaves a record, enables self-review and makes rollback easy.