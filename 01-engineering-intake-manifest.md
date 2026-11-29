---
id: PEOPLEOS-SDF-intake-manifest
title: Engineering Intake Manifest — PeopleOS R1
type: template
status: draft
version: 1.0.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [prd, planning-readiness-review]
feeds: [engineering-readiness-review, implementation-plan]
---

# Engineering Intake Manifest — PeopleOS R1

> Filled for this repository. Pins the PeopleOS [DPP](https://github.com/hyousaa/peopleos-dpp) at the commit below and registers the documents engineering consumes. Per SDF rules, DPP items are cited by identifier and never restated here.

## 1. DPP source

| Field | Value |
|---|---|
| DPP repository | [hyousaa/peopleos-dpp](https://github.com/hyousaa/peopleos-dpp) |
| Tag or commit pinned | `ad2544d3ff27dfd1f4dcb780d0b58fc9d4bfe1da` |
| Date pinned | 2026-11-29 |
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
| Working Agreements | draft | 0.1.0 | Required | Yes | Definition of Ready/Done used by the checks |
| Test Strategy | approved | 1.0.0 | Required | Yes | Unit and integration levels are developer-owned |
| Planning Readiness Review | in-review | 1.0.0 | Required | Yes | Decision: conditional go (items 3.3, 6.4 open) |
| Business Rules | approved | 1.0.0 | Required | Yes | BR-001 – BR-031 |
| Data Model | approved | 1.0.0 | Required | Yes | All MVP entities |
| API Specification | approved | 1.0.0 | Required (API exists) | Yes | API-001 – API-020 |
| UI Design, Prototype, Design System, Accessibility | draft | 1.0.0 | Required (UI) | Yes | S-05, S-06, S-07; UF-01 – UF-06 |
| Security Requirements, Access Control Matrix, Auth | approved | 1.0.0 | Required | Yes | SR-001 – SR-008; EX-01, EX-02 |
| Privacy Requirements, Data Classification | draft / approved | 1.0.0 | Required (personal data) | Yes | PD-001 – PD-008; open legal questions |
| Integration Specification | draft | 0.1.0 | Required (integrations exist) | Yes | INT-001 – INT-006; only INT-004 partial at MVP |
| Event Tracking Plan, Observability Strategy | draft | 1.0.0 | Required | Yes | EVT-001 – EVT-012; MON-001 – MON-006 |
| Environment Strategy, Infrastructure | draft | 1.0.0 | Recommended | Yes | Single demo environment; no production |
| Component Design | approved | 1.0.0 | Optional | Yes | Module layout |
| Requirements Traceability Matrix | in-review | 1.0.0 | Recommended (required in enterprise) | Yes | Cross-checks coverage |
| Risk Register | approved | 1.0.0 | Recommended | Yes | RISK-01 – RISK-12 |
| Release Plan | draft | 1.0.0 | Recommended | Yes | R1 at M8 |

## 4. Gaps

| Gap | Document | Blocking? | EQ | Owner | Due |
|---|---|---|---|---|---|
| Wireframes for approval-critical screens are a draft inventory only (readiness item 3.3) | Wireframe Spec | No — UI work uses the state tables in UI Design | EQ-001 | UX Designer | 2026-12-10 |
| Privacy obligations are open legal questions (readiness item 6.4) | Privacy Requirements | No for functional build; yes before any real data | EQ-002 | Product / Legal | Before first real deployment |
| No production/HA environment; single demo host (NFR-002 non-claim) | Environment Strategy | No — R1 is a demonstration release | EQ-003 | Engineering Lead | Out of R1 scope |

## Completion Criteria

- [x] The DPP source is pinned to an immutable reference (commit `ad2544d`).
- [x] Scope is listed as DPP IDs, with deferred items named (DEC-007, DEC-010).
- [x] Every needed document is registered with its status and version.
- [x] Every gap has an `EQ-`, an owner and a due date.
