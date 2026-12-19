---
id: PEOPLEOS-SDF-qe-handoff
title: QE Handoff Package — PeopleOS R1
type: project-document
framework_type: template
status: draft
version: 1.0.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [test-strategy, test-plan, test-scenarios]
feeds: [release-plan]
sdf_version: 0.3.0
---

# QE Handoff Package: PeopleOS R1

> Handoff for the R1 demonstration build. It records what is integrated, how to reach it, and what a tester still has to prove; it does not claim acceptance.

## 1. Build under test

| Field | Value |
|---|---|
| Build record | [BLD-002](06-build-record.md), tag `v1.2.0` |
| Backend revision | `1a39af9c80a8d8ea068a0648a5118d773ea1c75e` (`peopleos-be`) |
| Frontend revision | `a7e99017d3c74a2eb0bb963e80bc2f5fc24678b6` (`peopleos-fe`) |
| DPP pin | `4e7cf1f5d17f1db17abe7a3696d66f96b5a79e04` |
| Environment | One `docker compose` stack: db, migrate, seed, api, web on `http://localhost:8080` |
| Credentials | Seeded demo users (`admin@`, `manager@`, `employee@acme.test`) with the operator-supplied `SEED_PASSWORD` |

## 2. Scope and Status

Every in-scope acceptance criterion and the work item that integrated it. "Integrated" means the code and its automated test merged; it does not mean QE accepted it.

| AC | Work item | State |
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

Integrated areas and their evidence: auth/tenant/RBAC and isolation (backend integration + isolation suites), organisation and employees (integration tests), workflow configuration and ordered approval (integration tests incl. single-decision guard), leave ledger debit/reversal, change requests with before/after audit, notifications, audit read and the hash chain, dashboard, security limits and `/metrics`, role lifecycle with system-role immutability, HTTP tenant isolation, and the frontend shell and screens (14 Vitest tests plus the production build).

## 3. Journeys for QE

| # | Journey | State |
|---|---|---|
| J1 | Login as administrator, manager and employee | Pass (local, container and CI e2e) |
| J2 | Onboarding request with two-level approval | Pass (local, container and CI e2e) |
| J3 | Employee change request applied through approval | Pass (local, container and CI e2e) |
| J4 | Leave approved with exactly one balance debit | Pass (local, container and CI e2e) |
| J5 | Auditor reconstructs an approval chain | Pass (local, container and CI e2e) |
| J6 | Administrator creates, edits and deletes a role | Pass (local, container and CI e2e) |
| J7 | System roles stay read-only | Pass (local, container and CI e2e) |

The Playwright journey job runs against the compose stack in CI; J1 – J7 and the accessibility sweep are automated.

## 4. Known limits and exclusions

- Solo build: no independent reviewer (RISK-07).
- Demonstration release: no production environment, no HA, no 24/7 support.
- No WCAG conformance claim; axe-core runs on login and every main screen, and a manual keyboard pass is recorded.
- No rollback rehearsal; the environment is recreated.
- Tenant isolation is proven over HTTP for the listed cases; the full endpoint × role matrix (TS-040) remains open.
- Role creation, rename, activate/deactivate and delete are covered in the UI; permissions editing and role lifecycle both refuse system roles.
- AC-023 leave-type administration is implemented; the demo does not depend on it.

## 5. Entry criteria for QE

- `docker compose up --build` completes with the seed dependency satisfied.
- `http://localhost:8080/readyz` returns 200.
- `/metrics` returns counters.
- The five journeys from §3 are understood; J1 has an automated fallback.

## 6. R1.1 hardening addendum

The build under test for the hardening pass is backend `8c36242` with frontend unchanged. Section 1 still describes the R1 demonstration build. This addendum records the delta only.

| Area | Change |
|---|---|
| Runtime audit role | The API connects as `peopleos_app`; `UPDATE` and `DELETE` on `audit_logs` are denied by the database (ADR-0005, DEC-067) |
| TS-040 | The full route by role matrix is automated across five profiles. The earlier open limit is closed |
| Persistence boundary | SQL now lives in repository adapters only (ADR-0007). API behaviour is unchanged |
| Verification | `make check` and CI run `50485903125` green; demo stack returns `/readyz` 200 and a seeded admin login 200 |
| Still open | Solo review, no production environment, no WCAG conformance claim, no rollback rehearsal and no full endpoint-by-scope matrix beyond the recorded negative cases |

## Completion Criteria

- [x] Build, revisions and environment are recorded.
- [x] Integrated areas cite evidence.
- [x] Known limits are stated, not implied.
- [x] Every journey has an automated or recorded manual result (eight Playwright tests green locally and in CI run `50308086190`).