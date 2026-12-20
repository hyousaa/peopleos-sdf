---
id: PEOPLEOS-SDF-implementation-plan
title: Implementation Plan — PeopleOS R1
type: project-document
framework_type: template
status: draft
version: 1.2.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [user-stories, architecture-overview]
feeds: [change-description, build-record]
sdf_version: 0.3.0
---

# Implementation Plan — PeopleOS R1

> Filled for this repository. Breaks R1 into work items (`WI-`), each citing the DPP items it implements. DPP identifiers come from the pinned commit in the [Intake Manifest](01-engineering-intake-manifest.md); they are never redefined here.

## 1. Work items

> **Status column:** real progress. Every item starts `planned` and moves to `in-progress`, `in-review` and `integrated` as its change is merged. All nineteen R1 work items are integrated ([Readiness Review](02-engineering-readiness-review.md) §4, DEC-023), as are the three R1.1 hardening items WI-020 to WI-022 and the bug-class hardening item WI-023.

> **Repository layout (ADR-0006):** WI-001 covers creating `peopleos-be` (renamed from `peopleos`) and the empty `peopleos-fe` repository; the Foundation code lives only in `peopleos-be`. WI-017 is the first work item that writes code in `peopleos-fe`.

> **Foundation build record (2026-12-12):** WI-001 – WI-004 and WI-014 merged into `main` through PRs [#1](https://github.com/hyousaa/peopleos-be/pull/1) – [#6](https://github.com/hyousaa/peopleos-be/pull/6). The `check` workflow passes on the merged tip, including build, unit, integration, isolation, lint, `govulncheck` and gitleaks. The Go directive is `1.27.5` so the CI toolchain carries the patched standard library.

> **WI-005 build record (2026-12-13):** organisation administration merged into `main` at `4f2a449` in `peopleos-be`; the `check` run covers build, unit, integration, isolation, lint, `govulncheck` and gitleaks. Migration `0008` adds `departments.manager_employee_id` and the `organisation:read` permission (DEC-024). Integration tests prove uniqueness, tree depth, manager audit before/after and tenant scoping.

> **WI-006 build record (2026-12-13):** employee records, directory, self-service and history merged at `1e7cb0f` in `peopleos-be`. Scoped reads (tenant, department, own) are enforced and proven by integration tests; AC-012 change requests are not part of this item (DEC-025).

> **WI-007 build record (2026-12-13):** the workflow definition and versioning engine merged at `d215a72` in `peopleos-be`. Versions are immutable once stored, exactly one version may be active, and approver rules are validated at save time (AC-019.2). AC-019.3 is proven at the configuration layer: activation changes no existing version or step. Pinning a version to a running instance is WI-008.

> **WI-008 build record (2026-12-13):** request submission and approval merged at `a1db15f` in `peopleos-be`. Submission pins the active version and writes Submitted then InReview; approvals advance in order; a version-guarded update makes a second or concurrent decision return 409; rejection requires a reason; self-approval and inactive requesters are refused. AC-019.4 is proven: a new request uses the newly active version while the running instance keeps its pin.

> **WI-010 build record (2026-12-13):** leave balances, requests, ledger debit and reversal merged at `6233033` in `peopleos-be`. Working days exclude weekends only; a year's balance is granted lazily; final approval writes one approval transaction keyed by the instance; cancellation of approved leave writes a reversal. AC-023 leave-type administration stays out (Should, WI-019) — the demo types are seeded.

> **WI-009 / WI-018 build record (2026-12-13):** employee change requests merged with the leave work. Allow-listed fields create an `employee_change` instance and apply only on final approval, writing `employee_changes` and an audit event that references the instance (AC-012.1-.4, AC-013.2). Status and salary are refused (BR-011).

> **WI-011 / WI-012 / WI-013 build record (2026-12-13):** notifications, audit read and dashboard merged at `769b030` in `peopleos-be`. Notifications are delivered in the decision transaction to the approver, the requester on terminal status, and tenant-scope `employee:read` holders on an applied employee change, excluding the actor. `GET /audit-logs` requires `audit:read` and tenant scope; no write route exists. `GET /dashboard/summary` composes headcount, my pending approvals and request counts by permission, reusing the employee and request scopes.

> **WI-015 / WI-016 / WI-019 build record (2026-12-13):** security limits, telemetry and leave-type administration merged at `0cc6d2f` in `peopleos-be`. Auth is limited per IP and writes per user (429 + `Retry-After`); bodies over 1 MiB return 413. EVT-001 – EVT-012 are emitted as structured logs, and `/metrics` exposes HTTP and event counters without a new dependency. Leave types support list/create/update/delete with soft delete and in-use refusal (AC-023).

> **WI-017 build record (2026-12-13):** the frontend shell and the three approval-critical screens merged in `peopleos-fe` at `b6e4588`. React 18 + TypeScript + Vite with TanStack Query, cookie-only auth and per-feature inward layers. Pending Approvals, Request Detail (with 409/403 conflict states) and Workflow Configuration are implemented; other rail entries are explicit placeholders. `tsc --noEmit`, ESLint, 14 Vitest tests and the production build pass. Playwright covers the login screen; full journey specs need the seeded backend.

> **M8 demo environment (2026-12-13):** the one-command stack (db, migrate, seed, api, web) is defined in `peopleos-be`, images build in CI, and the remaining screens (dashboard, employees, leave, audit) merged in `peopleos-fe` at `d1a367f`. BLD-002 and the QE Handoff Package record the evidence; the compose run end to end and the five scripted journeys remain open.

> **Independent review (2026-12-10):** PR #6 fixed the seven blocking findings — failed-login bookkeeping lost to transaction rollback, internal errors reported as 404, non-atomic reset-token use, missing roles in `GET /users`, duplicate email reported as 500, shared test database between suites, and cookie lifetime ignoring config. Deferred with owner: DB-level audit immutability to WI-012 (the runtime role is still the owner); cross-tenant email ambiguity needs a tenant-resolution decision from the DPP before changing the login contract; port-layer SQL cleanup belongs in an ADR-led refactor. Remaining optional findings are minor and tracked in the review record.

| ID | Title | Type | Implements (DPP IDs) | Depends on | Status |
|---|---|---|---|---|---|
| WI-001 | Repository, build and automated checks baseline | Enabling | SR-008, Working Agreements DoD | — | integrated |
| WI-002 | Database schema baseline (all MVP tables) | Enabling | Data Model, BR-001, BR-002, ADR-0001 | — | integrated |
| WI-003 | Authentication: login, session, password reset | Feature | FR-001, US-001, AC-001.1, AC-001.2, AC-001.3, AC-001.4, NFR-001, API-001, API-002, API-003, API-029, API-030, ADR-0002 | WI-002 | integrated |
| WI-004 | RBAC: roles, permissions, tenant users, scopes | Feature | FR-002, US-002, US-003, US-004, AC-002.1, AC-002.2, AC-002.3, AC-003.1, AC-003.2, AC-004.1, AC-004.2, AC-004.3, NFR-002, API-021, API-022, API-023, API-024, API-025, API-026, API-027, API-028, ADR-0003 | WI-003 | integrated |
| WI-005 | Organisation: departments, positions, hierarchy | Feature | FR-003, US-005, US-006, US-007, US-008, AC-005.1, AC-005.2, AC-005.3, AC-005.4, AC-006.1, AC-006.2, AC-007.1, AC-007.2, AC-008.1, AC-008.2, API-008, API-031, API-032, API-033, API-034, API-035, API-036 | WI-002, WI-004 | integrated |
| WI-006 | Employee records, directory, self-service and history | Feature | FR-004, US-009, US-010, US-011, US-013, AC-009.1, AC-009.2, AC-009.3, AC-010.1, AC-010.2, AC-011.1, AC-011.2, AC-013.1, AC-013.2, BR-007, BR-008, BR-009, BR-012, BR-013, API-004, API-005, API-006, API-038 | WI-005 | integrated |
| WI-007 | Workflow definition and versioning engine | Feature | FR-005, US-019, AC-019.1, AC-019.2, AC-019.3, AC-019.4, ADR-0004, API-017, API-018, API-039 | WI-002, WI-004 | integrated |
| WI-008 | Request submission, ordered approval, decision integrity | Feature | FR-005, US-014, US-015, US-016, US-017, US-018, AC-014.1, AC-014.2, AC-014.3, AC-015.1, AC-015.2, AC-016.1, AC-016.2, AC-016.3, AC-016.4, AC-016.5, AC-017.1, AC-017.2, AC-017.3, AC-018.1, AC-018.2, BR-014, BR-015, BR-016, BR-017, BR-018, BR-019, BR-020, BR-021, BR-022, BR-023, NFR-005, NFR-006, API-009, API-010, API-011, API-012, API-013, API-040 | WI-007 | integrated |
| WI-009 | Request entry point and workflow wiring | Feature | FR-005, US-014, AC-014.1, AC-025.1, API-007, API-009 | WI-008 | integrated |
| WI-010 | Leave: balances, ledger, requests, approval debit | Feature | FR-005, US-020, US-021, US-022, US-024, AC-020.1, AC-020.2, AC-021.1, AC-021.2, AC-021.3, AC-021.4, AC-021.5, AC-022.1, AC-022.2, AC-024.1, AC-024.2, BR-024, BR-025, BR-026, BR-027, BR-028, BR-029, BR-030, BR-031, NFR-005, API-014, API-015, API-041, API-042 | WI-006, WI-008 | integrated |
| WI-011 | In-app notifications | Feature | FR-006, US-027, US-028, AC-027.1, AC-027.2, AC-028.1, AC-028.2, API-020, API-037 | WI-008 | integrated |
| WI-012 | Audit logging (append-only) and history views | Feature | FR-007, US-025, US-026, AC-025.1, AC-025.2, AC-025.3, AC-025.4, AC-026.1, AC-026.2, BR-012, NFR-010, ADR-0005, SR-007, API-016 | WI-002 | integrated |
| WI-013 | Role-aware dashboard and reporting | Feature | FR-008, US-029, US-030, US-031, AC-029.1, AC-029.2, AC-029.3, AC-030.1, AC-030.2, AC-031.1, AC-031.2, API-019 | WI-006, WI-008, WI-010 | integrated |
| WI-014 | Tenant isolation suite (CI gate) | Quality | NFR-003, BR-003, BR-004, BR-005, BR-006, MET-03, ADR-0003 | WI-004 | integrated |
| WI-015 | Security controls: input validation, secrets, rate limiting | Security | SR-001, SR-002, SR-003, SR-004, SR-005, SR-006 | WI-003 | integrated |
| WI-016 | Instrumentation: events and monitoring | Instrumentation | EVT-001, EVT-002, EVT-003, EVT-004, EVT-005, EVT-006, EVT-007, EVT-008, EVT-009, EVT-010, EVT-011, EVT-012, MON-001, MON-002, MON-003, MON-004, MON-005, MON-006, NFR-009 | WI-008, WI-012 | integrated |
| WI-017 | Frontend shell and the three approval-critical screens | Feature | FR-004, FR-005, US-012, US-016, US-019, UF-02, UF-03, UF-04, S-05, S-06, S-07, AC-012.1, AC-016.1, AC-019.1, NFR-011, NFR-012 | WI-008, WI-010 | integrated |
| WI-018 | Employee change requests through the workflow engine | Feature | FR-004, US-012, AC-012.1, AC-012.2, AC-012.3, AC-012.4, BR-010, BR-011, API-007 | WI-008 | integrated |
| WI-019 | Leave type administration (Should) | Feature | FR-005, US-023, AC-023.1, AC-023.2 | WI-010 | integrated |
| WI-020 | Restricted runtime database role for append-only audit | Security | ADR-0005, DEC-067, NFR-010, SR-007, AC-025.1 | WI-012 | integrated |
| WI-021 | Complete TS-040 authorisation matrix suite | Quality | TS-040, NFR-002, NFR-003, SR-001, SR-002, BR-004, MET-03 | WI-014 | integrated |
| WI-022 | Move persistence SQL out of usecases into adapters | Enabling | ADR-0006, ADR-0007 | WI-004 | integrated |
| WI-023 | Bug-class hardening: JSON contract, screen error boundary, journey cleanup | Quality | DEC-069, DEC-070, DEC-071, NFR-011, NFR-012 | WI-017 | integrated |

> WI-020 to WI-023 close recorded review gaps and add no new product requirement or acceptance criterion. WI-022 is Enabling because ADR-0007 defines the boundary without changing behaviour. WI-023 is Quality because it hardens contracts and error behaviour without changing a user-facing feature.
>
> Type is **Feature**, **Enabling**, **Instrumentation**, **Security** or **Quality** per the SDF rule. Every Feature item cites at least one `FR-` or `US-`; Quality and Security items cite the `NFR-` or `SR-` they satisfy.

## 2. Coverage check

Every in-scope Must acceptance criterion has an implementing work item.

| AC | Implemented by | Status |
|---|---|---|
| AC-001.1 | WI-003 | integrated |
| AC-001.2 | WI-003 | integrated |
| AC-001.3 | WI-003 | integrated |
| AC-001.4 | WI-003 | integrated |
| AC-002.1 | WI-004 | integrated |
| AC-002.2 | WI-004 | integrated |
| AC-002.3 | WI-004 | integrated |
| AC-003.1 | WI-004 | integrated |
| AC-003.2 | WI-004 | integrated |
| AC-004.1 | WI-004 | integrated |
| AC-004.2 | WI-004 | integrated |
| AC-004.3 | WI-004 | integrated |
| AC-005.1 | WI-005 | integrated |
| AC-005.2 | WI-005 | integrated |
| AC-005.3 | WI-005 | integrated |
| AC-005.4 | WI-005 | integrated |
| AC-006.1 | WI-005 | integrated |
| AC-006.2 | WI-005 | integrated |
| AC-007.1 | WI-005 | integrated |
| AC-007.2 | WI-005 | integrated |
| AC-008.1 | WI-005 | integrated |
| AC-008.2 | WI-005 | integrated |
| AC-009.1 | WI-006 | planned |
| AC-009.2 | WI-006 | planned |
| AC-009.3 | WI-006 | planned |
| AC-010.1 | WI-006 | planned |
| AC-010.2 | WI-006 | planned |
| AC-011.1 | WI-006 | planned |
| AC-011.2 | WI-006 | planned |
| AC-012.1 | WI-018 | integrated |
| AC-012.2 | WI-018 | integrated |
| AC-012.3 | WI-018 | integrated |
| AC-012.4 | WI-018 | integrated |
| AC-013.1 | WI-006 | planned |
| AC-013.2 | WI-006 | planned |
| AC-014.1 | WI-008 | integrated |
| AC-014.2 | WI-008 | integrated |
| AC-014.3 | WI-008 | integrated |
| AC-015.1 | WI-008 | integrated |
| AC-015.2 | WI-008 | integrated |
| AC-016.1 | WI-008 | integrated |
| AC-016.2 | WI-008 | integrated |
| AC-016.3 | WI-008 | integrated |
| AC-016.4 | WI-008 | integrated |
| AC-016.5 | WI-008 | integrated |
| AC-017.1 | WI-008 | integrated |
| AC-017.2 | WI-008 | integrated |
| AC-017.3 | WI-008 | integrated |
| AC-018.1 | WI-008 | integrated |
| AC-018.2 | WI-008 | integrated |
| AC-019.1 | WI-007 | integrated |
| AC-019.2 | WI-007 | integrated |
| AC-019.3 | WI-007 | integrated |
| AC-019.4 | WI-007 | integrated |
| AC-020.1 | WI-010 | integrated |
| AC-020.2 | WI-010 | integrated |
| AC-021.1 | WI-010 | integrated |
| AC-021.2 | WI-010 | integrated |
| AC-021.3 | WI-010 | integrated |
| AC-021.4 | WI-010 | integrated |
| AC-021.5 | WI-010 | integrated |
| AC-022.1 | WI-010 | integrated |
| AC-022.2 | WI-010 | integrated |
| AC-023.1 | WI-019 | integrated |
| AC-023.2 | WI-019 | integrated |
| AC-024.1 | WI-010 | integrated |
| AC-024.2 | WI-010 | integrated |
| AC-025.1 | WI-012 | integrated |
| AC-025.2 | WI-012 | integrated |
| AC-025.3 | WI-012 | integrated |
| AC-025.4 | WI-012 | integrated |
| AC-026.1 | WI-011 | integrated |
| AC-026.2 | WI-011 | integrated |
| AC-027.1 | WI-011 | integrated |
| AC-027.2 | WI-011 | integrated |
| AC-028.1 | WI-011 | integrated |
| AC-028.2 | WI-011 | integrated |
| AC-029.1 | WI-013 | integrated |
| AC-029.2 | WI-013 | integrated |
| AC-029.3 | WI-013 | integrated |
| AC-030.1 | WI-013 | integrated |
| AC-030.2 | WI-013 | integrated |
| AC-031.1 | WI-013 | integrated |
| AC-031.2 | WI-013 | integrated |

## 3. Sequencing

```mermaid
flowchart LR
  WI-001 --> WI-002
  WI-002 --> WI-003 --> WI-004
  WI-002 --> WI-005 --> WI-006
  WI-004 --> WI-007 --> WI-008 --> WI-009
  WI-006 --> WI-010
  WI-008 --> WI-010
  WI-008 --> WI-011
  WI-002 --> WI-012
  WI-006 --> WI-013
  WI-008 --> WI-013
  WI-010 --> WI-013
  WI-004 --> WI-014
  WI-003 --> WI-015
  WI-008 --> WI-016
  WI-012 --> WI-016
  WI-008 --> WI-017
  WI-010 --> WI-017
  WI-008 --> WI-018
  WI-010 --> WI-019
  WI-012 --> WI-020
  WI-014 --> WI-021
  WI-004 --> WI-022
```

Risk first: identity and tenant isolation (WI-003, WI-004, WI-014) precede the workflow engine (WI-007, WI-008), because the approval-integrity claim (MET-07) depends on both the tenant boundary and the concurrency guard being right.

## 4. Out of plan

SSO/SAML and SCIM (INT-001, INT-002) are deferred by DEC-010. Payroll, attendance, recruitment and performance are out of scope by DEC-007. These are DPP decisions, not engineering cuts.

## Completion Criteria

- [x] Every in-scope Must AC appears in the coverage check with a work item.
- [x] Every work item cites DPP IDs or is labelled Enabling with a reason.
- [x] Instrumentation and security requirements in scope have work items.
- [x] Dependencies and sequencing are recorded.
