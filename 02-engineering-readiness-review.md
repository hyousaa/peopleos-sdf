---
id: PEOPLEOS-SDF-readiness-review
title: Engineering Readiness Review — PeopleOS R1
type: project-document
framework_type: template
status: draft
version: 1.0.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [planning-readiness-review]
feeds: [implementation-plan]
sdf_version: 0.3.0
---

# Engineering Readiness Review — PeopleOS R1

> Filled for this repository. Assesses the [DPP entry criteria](https://github.com/RakhaYandra/sdf/blob/main/docs/04-dpp-integration.md#4-entry-criteria-dpp--sdf) for R1 against the pinned DPP. The DPP Planning Readiness Review concluded **conditional go**; this review decides whether engineering can start within those conditions.

## 1. Entry criteria

| # | Criterion | Result | Evidence (DPP ID or document) |
|---|---|---|---|
| 1 | DPP Planning Readiness Review concluded for the scope | Partial | Planning Readiness Review §8: conditional go for Foundation; items 3.3 and 6.4 are blocking; next review after M3 (EQ-005) |
| 2 | Every Must FR has stories; every story has AC | Met | FR-001 – FR-008 → US-001 – US-031; AC-001.1 – AC-031.2 |
| 3 | In-scope NFRs have measurable targets | Met | NFR-001 – NFR-012, each with a target and verification |
| 4 | Architecture decisions recorded; stack covers first work items | Met | ADR-0001 – ADR-0005; Technology Stack §1–§5 |
| 5 | Contracts exist for in-scope behaviour that uses them | Met | API-001 – API-020; Data Model; INT-001 – INT-006 registered |
| 6 | Design exists for in-scope UI work | Partial | UI Design S-05/S-06/S-07 with state tables; wireframes are a draft inventory (EQ-001) |
| 7 | Security and privacy requirements exist where needed | Met | SR-001 – SR-008; PD-001 – PD-008; privacy questions open (EQ-002) |
| 8 | Working Agreements define Ready and Done | Partial | Working Agreements §1–§5 are complete, but the document is `draft` (EQ-004) |
| 9 | DPP version pinned in the Intake Manifest | Met | Commit `23a3087` in the Intake Manifest §1 |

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
| Draft DPP documents consumed | EQ-004 | Work that depends on each | Product Manager | 2026-12-10 |
| DPP gate beyond Foundation | EQ-005 | WI-005 – WI-013, WI-015 – WI-017 | Product Manager | After M3 |

EQ-006 is closed: DPP commit `23a3087` specifies all 24 tables, records composite tenant keys and defers monthly audit partitioning. WI-003 is no longer held by it.

## 4. Decision

| | |
|---|---|
| **Outcome** | Go with conditions — Foundation only |
| **Work that may start** | WI-001 – WI-004 and WI-014 (repository and schema baseline, authentication, RBAC and tenant context, tenant isolation suite), matching the DPP gate "build may start on Foundation (auth, tenant, RBAC)" |
| **Work that waits, and for what** | WI-005 – WI-013 and WI-015 – WI-017 wait for the DPP Planning Readiness Review after M3 (EQ-005). WI-017 also waits for EQ-001 |
| **Conditions** | EQ-001 (wireframes) and EQ-002 (privacy) are DPP blocking items: engineering does not downgrade them. The DPP owners must answer or explicitly defer them and record that as a DPP decision. EQ-003 is out of R1. EQ-004 tracks the draft inputs |
| **Decided by / date** | Engineering Lead · 2026-11-29 |

> The remaining work starts only after the DPP records a new gate decision. When it does, this review is repeated in light form and the date and outcome are added here.

## Completion Criteria

- [x] Every criterion has a result and evidence.
- [x] Each "Partial" or "Not met" has an `EQ-` or is a recorded condition.
- [x] The decision is not wider than the DPP Planning Readiness Review decision.
- [x] The decision and decider are recorded.
