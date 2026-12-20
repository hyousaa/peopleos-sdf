# PeopleOS — Software Development Documents (SDF)

This repository holds the **engineering delivery documents** for PeopleOS, written against the [Software Development Framework (SDF)](https://github.com/RakhaYandra/sdf). It consumes the [PeopleOS planning set (DPP)](https://github.com/hyousaa/peopleos-dpp) and turns approved planning into implemented, reviewed and buildable software, then hands it to quality engineering with evidence.

SDF and DPP are complementary, not duplicate:

- **DPP** owns *what* to build and *why* — requirements, architecture, design and quality plans.
- **SDF** (this repo) owns *how* it is built, integrated, reviewed and packaged — and never restates DPP content. DPP items are cited by identifier.

## The pinned DPP

Engineering builds from an immutable DPP reference:

| | |
|---|---|
| DPP repository | [hyousaa/peopleos-dpp](https://github.com/hyousaa/peopleos-dpp) |
| Pinned commit | `58b9c957c822d4de9ac1b08673bfda260ffbd67e` |
| Release | R1 (MVP) — FR-001 – FR-008, NFR-001 – NFR-012, plus R1.1 hardening with no new scope |
| Deferred | SSO/SAML, SCIM by DEC-010; payroll/attendance/recruitment by DEC-007 |

## Documents

| # | Document | SDF activity | What it does |
|---|---|---|---|
| 1 | [Engineering Intake Manifest](01-engineering-intake-manifest.md) | Intake | Pins the DPP commit and registers every consumed document; lists gaps as `EQ-` |
| 2 | [Engineering Readiness Review](02-engineering-readiness-review.md) | Intake | Go / no-go against the DPP entry criteria. Go for all remaining work after the M3 review held 2026-12-13 (DEC-023) |
| 3 | [Implementation Plan](03-implementation-plan.md) | Intake, Implement | 19 work items (`WI-`) mapped to DPP IDs; 84 acceptance criteria coverage check |
| 4 | [Engineering Query Log](04-engineering-query-log.md) | All | Questions, conflicts and gaps sent to DPP owners (`EQ-`) |
| 5 | [Baseline Setup Record](05-baseline-setup-record.md) | Baseline | Repository, standards, environment, configuration, build and checks |
| — | Change Descriptions | Implement, Review | One per change, as the pull request description in the code repository |
| 6 | [Build Record](06-build-record.md) | Build | BLD-001 (Foundation) and BLD-002 (R1 demonstration build), with the recorded checks, journeys, performance and restore rehearsal |
| 7 | [QE Handoff Package](07-qe-handoff-package.md) | Handoff | R1 handoff: build under test, integrated areas, the five journeys and the known limits |

`coding-conventions.md`, `git-workflow.md`, `review-standard.md`, `configuration-management.md`, `engineering-security.md`, `engineering-documentation.md` and the checklists are the SDF standards adopted as-is by the [Baseline Setup Record](05-baseline-setup-record.md). `prompts/` and `skills/` carry the engineering procedures adopted from SDF `dc904a6`. `AGENTS.md` navigation is local-only and not versioned in any PeopleOS repository.

## Follow one thread (illustrative)

The chain from a DPP requirement to a QE handoff, shown with the illustrative samples. The sample documents were written against an earlier DPP pin than the one above; they are illustrative only, and the live pin is the Intake Manifest.

1. **DPP requirement** — FR-005 workflow management, US-016 approve a request, AC-016.5 concurrent double decision (in the [DPP](https://github.com/hyousaa/peopleos-dpp)).
2. **Pinned** — commit `94cef13` in the [Intake Manifest](01-engineering-intake-manifest.md).
3. **Work item** — WI-008 in the [Implementation Plan](03-implementation-plan.md) implements FR-005, US-016, AC-016.5, BR-022, NFR-006, ADR-0004.
4. **Change** — [Change Description WI-008](illustrative/06-change-description-wi-008.md) shows how it was built and verified (the concurrency harness supports TS-010).
5. **Build** — [BLD-001](illustrative/07-build-record.md).
6. **Handoff** — [QE Handoff Package](illustrative/08-qe-handoff-package.md) lists AC-016.5 as integrated so QE can run TS-010.

## Screens

Generated from the running demo (`assets/screens/`): login, pending approvals, request detail, workflow configuration, dashboard, employees, leave, audit, roles and notifications. Filenames state the screen and role; they are evidence of the demonstrated UI, not marketing renders.

## Verify

SDF ships `sdf-check` (Python 3.8+, standard library only). Clone the framework at the adopted commit, then run it in project mode against this folder and the pinned DPP:

```
git clone https://github.com/RakhaYandra/sdf.git ~/Projects/sdf
cd ~/Projects/sdf && git checkout b95c318
python3 scripts/sdf-check --project ../peopleOS/peopleos-sdf --dpp ../peopleOS/peopleos-dpp
python3 scripts/check-ai-docs
```

Expected: `sdf-check: project mode, 7 identifier documents and 45 documents link-checked` then `0 error(s), 0 warning(s)`, and `check-ai-docs: 11 AGENTS.md, 8 prompts, 4 skills, 0 error(s)` in a working copy with the local `AGENTS.md` navigation files. Every working folder carries a short local navigation file, excluded from git. The count changes when folders are added or removed. Verified on 2026-12-19.

Project mode checks that every `WI-`/`EQ-`/`BLD-` is defined once and referenced consistently, every Feature work item cites a DPP story, every in-scope Must acceptance criterion has a work item, and every cited DPP identifier exists in the pinned DPP.

## Combined PDF

[`exports/peopleos-sdf.pdf`](exports/peopleos-sdf.pdf) is a single PDF of every document, with a cover, a table of contents and Mermaid diagrams rendered as vector SVG. Generated by SDF's `export-pdf` script (Pandoc + headless Chromium):

```
python3 scripts/export-pdf --root /path/to/peopleos-sdf --out /path/to/peopleos-sdf/exports/peopleos-sdf.pdf
```

`exports/` is gitignored; the PDF is force-added deliberately, matching the framework convention.

## Status: a real build

PeopleOS is being built as code in a **separate repository** (`peopleos-be`, with `peopleos-fe` for the frontend). These documents record the engineering process; they do not contain the code.

- The Implementation Plan statuses are real. Foundation (WI-001 – WI-004, WI-014) merged into `main` through PRs #1 – #6 on 2026-12-12; WI-005 (organisation administration), WI-006 (employee records, directory, self-service and history), WI-007 (workflow definition and versioning), WI-008 (request submission and ordered approval), WI-009 (request wiring), WI-010 (leave balances, requests and ledger) and WI-018 (employee change requests) merged on 2026-12-13. WI-011 (notifications), WI-012 (audit read) and WI-013 (dashboard) also merged on 2026-12-13. WI-015 (security limits), WI-016 (instrumentation) and WI-019 (leave-type administration) closed the backend on 2026-12-13. WI-017 (frontend shell and the three approval-critical screens) merged in `peopleos-fe` on 2026-12-13. All nineteen work items are `integrated`. WI-023 hardens the JSON contract and screen error behaviour. The document set is aligned to DPP `9b5b33f` and SDF `dc904a6`: project AGENTS navigation, local prompts and skills, an interactive prototype in the DPP, and the new validators. R1.2 adds role lifecycle with system-role immutability, an HTTP tenant-isolation proof and a rerunnable performance baseline. R1.1 adds a hash-chained audit log with export checksum and verification, an editable non-system role matrix, the request list and an axe sweep. M8 evidence is recorded: the native one-command demo, eight Playwright journeys, axe checks, the Go performance smoke and the restore rehearsal passed; go/no-go is Go (demonstration release); the runtime-image container path also ran end to end, and the roles matrix plus notifications bell are in the UI.
- The M3-exit DPP review was held on 2026-12-13, ahead of its 2026-12-29 target, and returned Go (DEC-023). Every remaining work item may start; the order is now technical dependency only.
- Each pull request in the code repository carries its `WI-` and DPP IDs, following the Change Description template.
- BLD-002 records the R1 demonstration build, and the [QE Handoff Package](07-qe-handoff-package.md) is present with the five journeys and the known limits. [`illustrative/`](illustrative/) still holds samples with invented build facts, kept to show shape only; they are not a claim that anything was built.

## Limits, stated honestly

- **Solo review.** SDF's review standard is adapted for one developer; there is no independent reviewer (RISK-07). The [Baseline Setup Record](05-baseline-setup-record.md) §8 records this rather than pretending a second person verified the baseline.
- **No production system.** R1 is a demonstration release; [DPP Environment Strategy](https://github.com/hyousaa/peopleos-dpp/blob/main/09-release-ops/environment-strategy.md) states plainly that no production environment exists.
- **No compliance certification.** Audit logging is not compliance; see the DPP [Compliance Assessment](https://github.com/hyousaa/peopleos-dpp/blob/main/08-security/compliance-assessment.md).

## Licence

Content follows the SDF and DPP licences: documents CC BY 4.0, scripts MIT. PeopleOS-specific writing in this repository is released under the same terms.
