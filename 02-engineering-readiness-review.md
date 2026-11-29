---
id: PEOPLEOS-SDF-readiness-review
title: Engineering Readiness Review — PeopleOS R1
type: template
status: draft
version: 1.0.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [planning-readiness-review]
feeds: [implementation-plan]
---

# Engineering Readiness Review — PeopleOS R1

> Filled for this repository. Assesses the [DPP entry criteria](https://github.com/RakhaYandra/sdf/blob/main/docs/04-dpp-integration.md#4-entry-criteria-dpp--sdf) for R1 against the pinned DPP. The DPP Planning Readiness Review concluded **conditional go**; this review decides whether engineering can start within those conditions.

## 1. Entry criteria

| # | Criterion | Result | Evidence (DPP ID or document) |
|---|---|---|---|
| 1 | DPP Planning Readiness Review concluded for the scope | Met | Planning Readiness Review §8: conditional go; items 3.3 and 6.4 open |
| 2 | Every Must FR has stories; every story has AC | Met | FR-001 – FR-008 → US-001 – US-031; AC-001.1 – AC-031.2 |
| 3 | In-scope NFRs have measurable targets | Met | NFR-001 – NFR-012, each with a target and verification |
| 4 | Architecture decisions recorded; stack covers first work items | Met | ADR-0001 – ADR-0005; Technology Stack §1–§5 |
| 5 | Contracts exist for in-scope behaviour that uses them | Met | API-001 – API-020; Data Model; INT-001 – INT-006 registered |
| 6 | Design exists for in-scope UI work | Partial | UI Design S-05/S-06/S-07 with state tables; wireframes are a draft inventory (EQ-001) |
| 7 | Security and privacy requirements exist where needed | Met | SR-001 – SR-008; PD-001 – PD-008; privacy questions open (EQ-002) |
| 8 | Working Agreements define Ready and Done | Met | Working Agreements §1–§5 (status draft but content complete) |
| 9 | DPP version pinned in the Intake Manifest | Met | Commit `ad2544d` in the Intake Manifest §1 |

## 2. Engineering risks

| Risk | Related DPP risk | Likelihood / Impact | Response | Owner |
|---|---|---|---|---|
| Approval race condition not reproduced deterministically in tests | RISK-04 | M / H | Explicit concurrency harness with controlled interleaving; TS-010 | Engineering Lead |
| Leave balance double debit | RISK-05 | L / H | Append-only ledger + unique idempotency key; TS-017 | Engineering Lead |
| Tenant filter missed in one query | RISK-03 | L / H | ADR-0003 double enforcement; isolation suite in CI (MET-03) | Architect |
| Solo build has no second reviewer | RISK-07 | H / M | ADRs and decision log before code; self-review checklist | Product |
| UI work blocked by draft wireframes | RISK-09 (adjacent) | M / M | Build from UI Design state tables; EQ-001 | UX Designer |

## 3. Unresolved decisions

| Decision needed | EQ | Blocks which work | Owner | Due |
|---|---|---|---|---|
| Wireframe fidelity for approval-critical screens | EQ-001 | UI polish on S-05/S-06/S-07, not backend | UX Designer | 2026-12-10 |
| Applicable privacy law and employee-data obligations | EQ-002 | Nothing in the demo; blocks any real deployment | Product / Legal | Before real deployment |
| Whether a separate HA environment is ever needed | EQ-003 | Nothing in R1 | Engineering Lead | Out of R1 scope |

## 4. Decision

| | |
|---|---|
| **Outcome** | Go — with the conditions below |
| **Conditions** | EQ-001 tracked but does not block backend; EQ-002 out of R1 scope because there is no real personal data; EQ-003 explicitly out of R1 |
| **Decided by / date** | Engineering Lead · 2026-11-29 |

## Completion Criteria

- [x] Every criterion has a result and evidence.
- [x] Each "Partial" has an `EQ-` or is a recorded condition.
- [x] The decision and decider are recorded.
