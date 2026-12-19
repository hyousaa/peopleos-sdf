# AGENTS.md — PeopleOS SDF

## Repository purpose

This repository holds the engineering delivery documents for PeopleOS: intake, readiness, implementation plan, query log, baseline, build record and QE handoff. It consumes the pinned [PeopleOS DPP](../peopleos-dpp) by identifier and never restates its requirements.

SDF owns how the software is implemented, reviewed, integrated, built and handed off. Planning decisions, requirements and architecture belong to DPP; verification and release operations belong to the quality-engineering and operations layers.

## Architectural responsibilities

| This repository owns | This repository does not own |
|---|---|
| Engineering intake and the DPP pin | Product requirements and prioritisation |
| Work-item planning and traceability to DPP IDs | Architecture and UI decisions |
| Baseline, standards adoption and build definition | Test execution and UAT |
| Build record, QE handoff and delivery evidence | Deployment, monitoring and production operations |
| Engineering query records (`EQ-`) | Changes to DPP content or the decision log |

When a DPP input is unclear, raise an `EQ-` and record it in the query log. Do not decide product behaviour inside an engineering document.

## Directory structure

```
.
├── AGENTS.md                          AI entry point and navigation (this file)
├── README.md                          status, verify commands, honest limits
├── 01-engineering-intake-manifest.md  DPP pin, document register, gaps
├── 02-engineering-readiness-review.md entry criteria and decision
├── 03-implementation-plan.md          WI items and AC coverage
├── 04-engineering-query-log.md        EQ questions and outcomes
├── 05-baseline-setup-record.md        repositories, standards, environment, checks
├── 06-build-record.md                 BLD-001, BLD-002 and addenda
├── 07-qe-handoff-package.md           build under test, journeys and limits
├── coding-conventions.md              adopted coding standard
├── configuration-management.md        adopted configuration standard
├── engineering-documentation.md       adopted documentation standard
├── engineering-security.md            adopted security standard
├── git-workflow.md                    adopted Git standard
├── review-standard.md                 adopted review standard
├── intake.md  merge-ready.md  build-ready.md  qe-handoff.md
├── prompts/                           eight structured engineering prompts
├── skills/                            four reusable SKILL.md capabilities
├── assets/screens/                    portfolio screenshots of the demo
├── illustrative/                      sample documents, clearly not real evidence
└── exports/                           generated combined PDF
```

## Important documentation references

| Need | Read |
|---|---|
| Current status and limits | [README.md](README.md) |
| Pinned DPP revision and gaps | [Engineering Intake Manifest](01-engineering-intake-manifest.md) |
| Whether work may start | [Engineering Readiness Review](02-engineering-readiness-review.md) |
| Work items and acceptance coverage | [Implementation Plan](03-implementation-plan.md) |
| Open questions sent to DPP | [Engineering Query Log](04-engineering-query-log.md) |
| Build and check commands | [Baseline Setup Record](05-baseline-setup-record.md) |
| Recorded builds and CI runs | [Build Record](06-build-record.md) |
| Handoff scope and journeys | [QE Handoff Package](07-qe-handoff-package.md) |
| Framework rules | [SDF at `dc904a6`](https://github.com/RakhaYandra/sdf/tree/dc904a6) |

## Applicable skills and prompts

Load only the prompt or skill the current activity needs.

| Activity | Prompt | Skill |
|---|---|---|
| Intake, readiness, requirements | [requirements-analysis](prompts/requirements-analysis.md), [planning](prompts/planning.md) | [intake-and-readiness](skills/intake-and-readiness/SKILL.md) |
| Implementation and refactoring | [implementation](prompts/implementation.md), [refactoring](prompts/refactoring.md) | [implement-work-item](skills/implement-work-item/SKILL.md) |
| Review and integration | [code-review](prompts/code-review.md), [integration](prompts/integration.md) | [review-and-integrate](skills/review-and-integrate/SKILL.md) |
| Debugging | [debugging](prompts/debugging.md) | [implement-work-item](skills/implement-work-item/SKILL.md) |
| Build and handoff | [build-validation](prompts/build-validation.md) | [build-and-handoff](skills/build-and-handoff/SKILL.md) |

Catalogues: [prompts/AGENTS.md](prompts/AGENTS.md) and [skills/AGENTS.md](skills/AGENTS.md). Prompt and skill bodies are upstream-identical apart from links rewritten to this project's numbered documents; Framework links point at SDF `dc904a6`.

## Workflow navigation

1. Confirm the DPP pin and document register: [Intake Manifest](01-engineering-intake-manifest.md).
2. Check entry criteria and the readiness decision: [Readiness Review](02-engineering-readiness-review.md).
3. Plan or update the work item with its DPP IDs: [Implementation Plan](03-implementation-plan.md), [planning prompt](prompts/planning.md).
4. Implement, review and integrate with the [implement-work-item](skills/implement-work-item/SKILL.md) and [review-and-integrate](skills/review-and-integrate/SKILL.md) skills.
5. Record checks and builds in the [Build Record](06-build-record.md); hand off with the [QE Handoff Package](07-qe-handoff-package.md).
6. Validate changes with `python3 scripts/sdf-check --project` and `python3 scripts/check-ai-docs` from the pinned SDF checkout.

## Engineering constraints

- Reference DPP items by identifier and pinned revision; never copy requirement text here.
- SDF owns `WI-`, `EQ-` and `BLD-` identifiers. Do not invent DPP identifiers.
- Every work item cites the DPP IDs it implements; every in-scope Must `AC-` has a work item.
- Record evidence only when it was actually produced. Unproven paths stay unproven in the README and handoff.
- Keep the solo-review limit and the demonstration-release scope stated.
- Do not edit `illustrative/` into real evidence; it exists to show document shape.
- Do not hand-edit generated PDFs in `exports/`.
- Prompt and skill copies follow SDF `dc904a6`; when the pin moves, update the baseline record and the copies together.

## Context loading strategy

1. Read this file.
2. Read the [README](README.md) for current status and limits.
3. Open only the numbered document or prompt/skill the task needs.
4. Read the DPP identifiers it cites from the pinned DPP revision.
5. Validate with `sdf-check --project` and `check-ai-docs` after changes.

Do not load all prompts, skills, screenshots or the illustrative set for one task.
