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
| Build record | [BLD-002](06-build-record.md) |
| Backend revision | `b21d7842ee392fa8671d1570813443590d7fee82` (`peopleos-be`) |
| Frontend revision | `d1a367fba39de5a37d95120b25846d7ece6063a9` (`peopleos-fe`) |
| DPP pin | `d0f7abd93d6dd9b79b7e187563ec9d69c25b5b83` |
| Environment | One `docker compose` stack: db, migrate, seed, api, web on `http://localhost:8080` |
| Credentials | Seeded demo users (`admin@`, `manager@`, `employee@acme.test`) with the operator-supplied `SEED_PASSWORD` |

## 2. What is integrated

| Area | Evidence |
|---|---|
| Auth, tenant, RBAC | Backend integration + isolation suites |
| Organisation, employees, scoped reads | Integration tests |
| Workflow configuration and ordered approval | Integration tests incl. single-decision guard |
| Leave ledger, debit and reversal | Integration tests |
| Employee change requests | Integration tests with before/after audit |
| Notifications, audit read, dashboard | Integration tests |
| Security limits and instrumentation | Integration tests, `/metrics` |
| Frontend shell and screens | 14 Vitest tests, production build |

## 3. Journeys for QE

| # | Journey | State |
|---|---|---|
| J1 | Login as administrator, manager and employee | Automated login spec; other roles manual |
| J2 | Onboarding request with two-level approval | Manual |
| J3 | Employee change request applied through approval | Manual |
| J4 | Leave approved with exactly one balance debit | Manual |
| J5 | Auditor reconstructs an approval chain | Manual |

The Playwright journey job against the compose stack is the remaining automation; until it exists, these are executed by hand and recorded in the release plan evidence table.

## 4. Known limits and exclusions

- Solo build: no independent reviewer (RISK-07).
- Demonstration release: no production environment, no HA, no 24/7 support.
- No WCAG conformance claim; axe-core and a keyboard pass are planned with the journey job.
- No rollback rehearsal; the environment is recreated.
- Roles & Permissions remains a placeholder screen; role administration is exercised through the API only.
- AC-023 leave-type administration is implemented; the demo does not depend on it.

## 5. Entry criteria for QE

- `docker compose up --build` completes with the seed dependency satisfied.
- `http://localhost:8080/readyz` returns 200.
- `/metrics` returns counters.
- The five journeys from §3 are understood; J1 has an automated fallback.

## Completion Criteria

- [x] Build, revisions and environment are recorded.
- [x] Integrated areas cite evidence.
- [x] Known limits are stated, not implied.
- [ ] Every journey has an automated or recorded manual result. (Open until the journey job or a manual run exists.)