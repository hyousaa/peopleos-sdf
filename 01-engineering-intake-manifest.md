---
id: PEOPLEOS-SDF-intake-manifest
title: Engineering Intake Manifest — PeopleOS R1
type: project-document
framework_type: template
status: draft
version: 1.20.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [prd, planning-readiness-review]
feeds: [engineering-readiness-review, implementation-plan]
sdf_version: 0.3.0
---

# Engineering Intake Manifest — PeopleOS R1

> Filled for this repository. Pins the PeopleOS [DPP](https://github.com/hyousaa/peopleos-dpp) at the commit below and registers the documents engineering consumes. Per SDF rules, DPP items are cited by identifier and never restated here.

## 1. DPP source

| Field | Value |
|---|---|
| DPP repository | [hyousaa/peopleos-dpp](https://github.com/hyousaa/peopleos-dpp) |
| Tag or commit pinned | `58b9c957c822d4de9ac1b08673bfda260ffbd67e` |
| Date pinned | 2026-12-13 |
| Pin change | `23a3087` → `61993e2` for DEC-013 (dated M3-exit gate review), DEC-014 (wireframe build reference) and DEC-015 (privacy deferral); `61993e2` → `94cef13` for the dated open questions and the closed readiness criterion; `94cef13` → `ee4ad99` for DEC-016 – DEC-022, the tenant slug, the optional login tenant parameter and the readiness items moved to Pass; `ee4ad99` → `cd3fd44` for DEC-023 (M3 review held), DEC-024 (department manager and organisation:read) and the API-008 tree endpoint; `cd3fd44` → `23aa805` for DEC-025 (employee change requests split to WI-018) and API-038; `23aa805` → `605bd86` for DEC-026 (workflow configuration surface, API-039 and the three approver rule kinds); `605bd86` → `cae4d5c` for DEC-027 (submission transitions, approver resolution, self-approval refusal, structural payload validation and API-040); `cae4d5c` → `75131a8` for DEC-028 – DEC-030 (leave working days and lazy balances, named Leave workflow, approval effects) and API-041/API-042; `75131a8` → `77c8cae` for DEC-031 – DEC-033 (notification delivery, audit read scope, dashboard composition); `77c8cae` → `b7d3c7e` for DEC-034 – DEC-036 (abuse limits, instrumentation, leave-type administration) and API-043 – API-046; `b7d3c7e` → `a553feb` for DEC-037 – DEC-039 (frontend architecture, cookie auth, WI-017 scope); `a553feb` → `d0f7abd` for DEC-040 – DEC-042 (one-command demo stack, remaining screens, scripted journeys); `d0f7abd` → `d846890` for DEC-043 – DEC-045 (demo dataset, evidence state); `d846890` → `ff91e8a` for DEC-046 – DEC-048 (native harness, Go smoke, Go decision) and the recorded M8 evidence; `ff91e8a` → `32bee9d` for DEC-049 – DEC-051 (runtime container path, read-only roles, notifications UI) and API-047; `32bee9d` → `bc77a39` for DEC-052 – DEC-054 (release tagging, portfolio assets, release notes); `bc77a39` → `d3a7d3a` for DEC-055 – DEC-058 (audit hash chain, role editor, request list, demo burst) and API-048/049; `d3a7d3a` → `4e7cf1f` for DEC-059 – DEC-061 (role lifecycle, isolation proof, perf baseline); `4e7cf1f` → `4c4e0cd` for DEC-063 – DEC-065 (DPP AGENTS, interactive prototype, SDF framework adoption); `4c4e0cd` → `12278b6` for DEC-066 (agent navigation files kept local only); `12278b6` → `8e3f907` to clarify the versioned Markdown count; `8e3f907` → `58b9c95` for ADR-0007 and DEC-067 (R1.1 hardening); no requirement or API content changed |
| Project manifest used | `00-foundation/project-manifest.yaml` |
| Profile (DPP) | enterprise |

## 2. Release scope

| Release | In-scope FR | In-scope NFR | Out of scope (deferred) |
|---|---|---|---|
| R1 | FR-001 – FR-008 | NFR-001 – NFR-012 | SSO/SAML, SCIM (INT-001, INT-002) by DEC-010; payroll, attendance, recruitment by DEC-007 |

All eight functional requirements are in scope for MVP because the demo journey touches each of them.

## 3. Document register

| DPP document | DPP status | Version | Needed? | Present? | Notes |
|---|---|---|---|---|---|
| PRD | approved | 1.0.0 | Required | Yes | FR-001 – FR-008, CON-01 – CON-05, DEP-01 – DEP-03 |
| User Stories | approved | 1.0.0 | Required | Yes | US-001 – US-031; AC-001.1 – AC-031.2 |
| Non-Functional Requirements | approved | 1.0.0 | Required | Yes | NFR-001 – NFR-012 |
| Architecture Overview and ADRs | approved | 1.0.0 | Required | Yes | ADR-0001 – ADR-0005 |
| Technology Stack | approved | 1.0.0 | Required | Yes | Go, Gin, pgx, PostgreSQL 16, React, TypeScript, Vite |
| Working Agreements | draft | 0.1.0 | Required | Yes | Definition of Ready/Done used by the checks; consumed as draft (EQ-004) |
| Test Strategy | approved | 1.0.0 | Required | Yes | Unit and integration levels are developer-owned |
| Planning Readiness Review | in-review | 1.3.0 | Required | Yes | M3-exit review held 2026-12-13 by DEC-023: Go for post-Foundation work, every criterion Pass. Consumed under EQ-004 (closed) |
| Business Rules | approved | 1.0.0 | Required | Yes | BR-001 – BR-031 |
| Data Model | approved | 1.3.1 | Required | Yes | All MVP entities; `tenants.slug` (DEC-022), `departments.manager_employee_id` (DEC-024), three approver rule kinds (DEC-026) |
| API Specification | approved | 1.8.0 | Required (API exists) | Yes | API-001 – API-046; adds the `tenant` login slug, the organisation tree, employee/request history, workflow definitions, leave history/cancellation and leave-type administration |
| UI Design, Prototype, Design System, Accessibility | draft | 1.0.0 | Required (UI) | Yes | S-05, S-06, S-07; UF-01 – UF-06; consumed as draft (EQ-004) |
| Security Requirements, Access Control Matrix, Auth | approved | 1.0.0 | Required | Yes | SR-001 – SR-008; EX-01, EX-02 |
| Privacy Requirements, Data Classification | draft / approved | 1.0.0 | Required (personal data) | Yes | PD-001 – PD-008; legal questions deferred until before any real deployment by DEC-015; consumed as draft (EQ-004) |
| Integration Specification | draft | 0.1.0 | Required (integrations exist) | Yes | INT-001 – INT-006; only INT-004 partial at MVP; consumed as draft (EQ-004) |
| Event Tracking Plan, Observability Strategy | draft | 1.0.0 | Required | Yes | EVT-001 – EVT-012; MON-001 – MON-006; consumed as draft (EQ-004) |
| Environment Strategy, Infrastructure | draft | 1.0.0 | Recommended | Yes | Single demo environment; no production; consumed as draft (EQ-004) |
| Component Design | approved | 1.0.0 | Optional | Yes | Module layout |
| Requirements Traceability Matrix | in-review | 1.1.0 | Recommended (required in enterprise) | Yes | Cross-checks coverage; every row now reaches a scenario. Consumed under EQ-004 (closed) |
| Risk Register | approved | 1.0.0 | Recommended | Yes | RISK-01 – RISK-12 |
| Release Plan | draft | 1.0.0 | Recommended | Yes | R1 at M8; consumed as draft (EQ-004) |

## 4. Gaps

| Gap | Document | Blocking? | EQ | Owner | Due |
|---|---|---|---|---|---|
| Wireframes for approval-critical screens are a draft inventory only | Wireframe Spec | No — closed by DEC-014: state tables plus layout inventory are the build reference, high-fidelity wireframes deferred | EQ-001 | UX Designer | Closed 2026-12-07 |
| Privacy obligations are open legal questions | Privacy Requirements | No — closed by DEC-015: deferred until before any real deployment; R1 carries synthetic data only | EQ-002 | Product / Legal | Closed 2026-12-07 |
| No production/HA environment; single demo host (NFR-002 non-claim) | Environment Strategy | No — R1 is a demonstration release | EQ-003 | Engineering Lead | Out of R1 scope |
| Several consumed DPP documents are not `approved` (see register) | Listed in section 3 | No — closed 2026-12-13: the pinned content is accepted as written, and any change moves the pin | EQ-004 | Product Manager | Closed 2026-12-13 |
| DPP gate is a go for Foundation, with a dated review at M3 exit before post-Foundation work | Planning Readiness Review §8 | No — the M3 review was held 2026-12-13 by DEC-023 and returned Go | EQ-005 | Product Manager | Closed 2026-12-13 |

## Completion Criteria

- [x] The DPP source is pinned to an immutable reference (commit `58b9c95`).
- [x] Scope is listed as DPP IDs, with deferred items named (DEC-007, DEC-010).
- [x] Every needed document is registered with its status and version.
- [x] Every gap has an `EQ-`, an owner and a due date.
- [x] Every consumed document that is not `approved` has an `EQ-` or a recorded condition.
