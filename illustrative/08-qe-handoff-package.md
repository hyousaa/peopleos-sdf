---
id: PEOPLEOS-SDF-qe-handoff
title: QE Handoff Package — BLD-001
type: project-document
framework_type: template
status: draft
version: 1.0.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [test-strategy]
feeds: []
sdf_version: 0.3.0
---

# QE Handoff Package — BLD-001

> Filled for this repository. Gives quality engineering the scope, evidence and known issues for BLD-001, which implements PeopleOS R1 against the pinned DPP. Illustrative content; no live QE team exists for the artifact.

## 1. Identity

Build: [BLD-001](07-build-record.md) · Source revision: per Build Record · DPP pin: `23a3087` at the time of this sample (live pin in the [Intake Manifest](../01-engineering-intake-manifest.md))

## 2. Scope and status

| AC | Implemented by | Status | Notes |
|---|---|---|---|
| AC-001.1 | WI-003 | integrated | |
| AC-001.2 | WI-003 | integrated | |
| AC-001.3 | WI-003 | integrated | |
| AC-001.4 | WI-003 | integrated | |
| AC-002.1 | WI-004 | integrated | |
| AC-002.2 | WI-004 | integrated | |
| AC-002.3 | WI-004 | integrated | |
| AC-003.1 | WI-004 | integrated | |
| AC-003.2 | WI-004 | integrated | |
| AC-004.1 | WI-004 | integrated | |
| AC-004.2 | WI-004 | integrated | |
| AC-004.3 | WI-004 | integrated | |
| AC-005.1 | WI-005 | integrated | |
| AC-005.2 | WI-005 | integrated | |
| AC-005.3 | WI-005 | integrated | |
| AC-005.4 | WI-005 | integrated | |
| AC-006.1 | WI-005 | integrated | |
| AC-006.2 | WI-005 | integrated | |
| AC-007.1 | WI-005 | integrated | |
| AC-007.2 | WI-005 | integrated | |
| AC-008.1 | WI-005 | integrated | |
| AC-008.2 | WI-005 | integrated | |
| AC-009.1 | WI-006 | integrated | |
| AC-009.2 | WI-006 | integrated | |
| AC-009.3 | WI-006 | integrated | |
| AC-010.1 | WI-006 | integrated | |
| AC-010.2 | WI-006 | integrated | |
| AC-011.1 | WI-006 | integrated | |
| AC-011.2 | WI-006 | integrated | |
| AC-012.1 | WI-006 | integrated | |
| AC-012.2 | WI-006 | integrated | |
| AC-012.3 | WI-006 | integrated | |
| AC-012.4 | WI-006 | integrated | |
| AC-013.1 | WI-006 | integrated | |
| AC-013.2 | WI-006 | integrated | |
| AC-014.1 | WI-009 | integrated | |
| AC-014.2 | WI-009 | integrated | |
| AC-014.3 | WI-009 | integrated | |
| AC-015.1 | WI-008 | integrated | |
| AC-015.2 | WI-008 | integrated | |
| AC-016.1 | WI-008 | integrated | |
| AC-016.2 | WI-008 | integrated | |
| AC-016.3 | WI-008 | integrated | |
| AC-016.4 | WI-008 | integrated | |
| AC-016.5 | WI-008 | integrated | |
| AC-017.1 | WI-008 | integrated | |
| AC-017.2 | WI-008 | integrated | |
| AC-017.3 | WI-008 | integrated | |
| AC-018.1 | WI-008 | integrated | |
| AC-018.2 | WI-008 | integrated | |
| AC-019.1 | WI-007 | integrated | |
| AC-019.2 | WI-007 | integrated | |
| AC-019.3 | WI-007 | integrated | |
| AC-019.4 | WI-007 | integrated | |
| AC-020.1 | WI-010 | integrated | |
| AC-020.2 | WI-010 | integrated | |
| AC-021.1 | WI-010 | integrated | |
| AC-021.2 | WI-010 | integrated | |
| AC-021.3 | WI-010 | integrated | |
| AC-021.4 | WI-010 | integrated | |
| AC-021.5 | WI-010 | integrated | |
| AC-022.1 | WI-010 | integrated | |
| AC-022.2 | WI-010 | integrated | |
| AC-023.1 | WI-010 | integrated | |
| AC-023.2 | WI-010 | integrated | |
| AC-024.1 | WI-010 | integrated | |
| AC-024.2 | WI-010 | integrated | |
| AC-025.1 | WI-012 | integrated | |
| AC-025.2 | WI-012 | integrated | |
| AC-025.3 | WI-012 | integrated | |
| AC-025.4 | WI-012 | integrated | |
| AC-026.1 | WI-012 | integrated | |
| AC-026.2 | WI-012 | integrated | |
| AC-027.1 | WI-011 | integrated | |
| AC-027.2 | WI-011 | integrated | |
| AC-028.1 | WI-011 | integrated | |
| AC-028.2 | WI-011 | integrated | |
| AC-029.1 | WI-013 | integrated | |
| AC-029.2 | WI-013 | integrated | |
| AC-029.3 | WI-013 | integrated | |
| AC-030.1 | WI-013 | integrated | |
| AC-030.2 | WI-013 | integrated | |
| AC-031.1 | WI-013 | integrated | |
| AC-031.2 | WI-013 | integrated | |

All in-scope Must acceptance criteria (AC-001.1 – AC-031.2) are integrated. NFR-001 – NFR-012 are addressed by WI-003, WI-008, WI-010, WI-012, WI-014, WI-016, WI-017; verification is QE's against the DPP Test Scenarios TS-001 – TS-020.

## 3. Verification evidence

Developer-level checks required by the DPP Test Strategy pass at the build revision: unit, integration (including the deterministic concurrency harness TS-010), the tenant isolation suite (MET-03), static analysis, and secrets/dependency scans. See [Build Record](07-build-record.md) §Results.

## 4. Known issues and deviations

| Item | Type | Reference | Impact |
|---|---|---|---|
| Wireframe fidelity for approval screens is draft | Unfinished (UI polish) | EQ-001 | Cosmetic only; behaviour matches UI Design state tables |
| Privacy obligations unconfirmed | Deviation (open legal question) | EQ-002 | No real personal data in R1; blocks only real deployment |
| MON-004 backup alert and SR-006 edge rate limiting depend on hosting | Unfinished (platform-level) | EQ-003 | Out of R1; QE should not expect platform-level controls |
| INT-001/INT-002 SSO and SCIM | Deferred | DEC-010 | Not in R1; no SSO/SCIM behaviour to test |

## 5. Test support

Use the `staging` configuration. Seed data: three tenants, 10k employees, departments at depth > 2, leave balances per type including zero and exact-fit, one- and multi-step workflows, one instance pinned to an old version. To reproduce the approval race, submit two parallel decisions with the same Idempotency-Key and If-Match. Audit is append-only; do not expect an update/delete path.

## 6. Instrumentation

| ID | Implemented by | Notes |
|---|---|---|
| EVT-001 – EVT-012 | WI-016 | Emitted by the service layer next to the business fact |
| MON-001 – MON-003, MON-005, MON-006 | WI-016 | Alert thresholds per DPP Observability Strategy |
| MON-004 | — | Platform-level (backup alert); see EQ-003 |
| NFR-009 (structured logs) | WI-016 | JSON logs with correlation id and tenant id |

## 7. Open queries

EQ-001 (wireframe fidelity), EQ-002 (privacy law), EQ-004 (draft DPP inputs) and EQ-005 (DPP gate beyond Foundation, assumed answered for this illustrative build) are listed; owners and dates in the [Query Log](../04-engineering-query-log.md). Neither blocks functional testing in R1.

## 8. Handoff decision

| | |
|---|---|
| Criteria met | All eight [handoff criteria](https://github.com/RakhaYandra/sdf/blob/main/docs/04-dpp-integration.md#8-sdf-to-qe-handoff-criteria), with the exceptions in §4 |
| Exceptions, accepted by, risk | MON-004 and SR-006 are platform-level and not in BLD-001 (EQ-003). Accepted by Engineering Lead 2027-02-05 (illustrative). Risk: low until an operations platform exists |
| Accepted by (QE Lead) / date | Pending QE acceptance (illustrative) |

## Completion Criteria

- [x] All eight handoff criteria are met or exceptions are recorded with an accepter.
- [x] Every in-scope Must AC shows an implementing work item and status.
