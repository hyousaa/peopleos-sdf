---
id: PEOPLEOS-SDF-readiness-review
title: Engineering Readiness Review — PeopleOS R1
type: project-document
framework_type: template
status: draft
version: 1.1.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [planning-readiness-review]
feeds: [implementation-plan]
sdf_version: 0.3.0
---

# Engineering Readiness Review — PeopleOS R1

> Filled for this repository. Assesses the [DPP entry criteria](https://github.com/RakhaYandra/sdf/blob/main/docs/04-dpp-integration.md#4-entry-criteria-dpp--sdf) for R1 against the pinned DPP. The DPP Planning Readiness Review concluded **go for Foundation** with a dated next review (DEC-013); this review decides whether engineering can start within those terms.

## 1. Entry criteria

| # | Criterion | Result | Evidence (DPP ID or document) |
|---|---|---|---|
| 1 | DPP Planning Readiness Review concluded for the scope | Met | Planning Readiness Review §8: Go for Foundation, no blocking items; next review dated at M3 exit, 2026-12-29 (DEC-013) |
| 2 | Every Must FR has stories; every story has AC | Met | FR-001 – FR-008 → US-001 – US-031; AC-001.1 – AC-031.2 |
| 3 | In-scope NFRs have measurable targets | Met | NFR-001 – NFR-012, each with a target and verification |
| 4 | Architecture decisions recorded; stack covers first work items | Met | ADR-0001 – ADR-0005; Technology Stack §1–§5 |
| 5 | Contracts exist for in-scope behaviour that uses them | Met | API-001 – API-020; Data Model; INT-001 – INT-006 registered |
| 6 | Design exists for in-scope UI work | Met | UI Design S-05/S-06/S-07 state tables plus the Wireframe Spec layout inventory; high-fidelity wireframes deferred by DEC-014 |
| 7 | Security and privacy requirements exist where needed | Met | SR-001 – SR-008; PD-001 – PD-008; privacy obligations deferred by DEC-015 until before any real deployment |
| 8 | Working Agreements define Ready and Done | Partial | Working Agreements §1–§5 are complete, but the document is `draft` (EQ-004) |
| 9 | DPP version pinned in the Intake Manifest | Met | Commit `61993e2` in the Intake Manifest §1 |

## 2. Engineering risks

| Risk | Related DPP risk | Likelihood / Impact | Response | Owner |
|---|---|---|---|---|
| Approval race condition not reproduced deterministically in tests | RISK-04 | M / H | Explicit concurrency harness with controlled interleaving; TS-010 | Engineering Lead |
| Leave balance double debit | RISK-05 | L / H | Append-only ledger + unique idempotency key; TS-017 | Engineering Lead |
| Tenant filter missed in one query | RISK-03 | L / H | ADR-0003 double enforcement; isolation suite in CI (MET-03) | Architect |
| Solo build has no second reviewer | RISK-07 | H / M | ADRs and decision log before code; self-review checklist | Product |
| UI work blocked by draft wireframes | RISK-09 (adjacent) | L / L | Closed by DEC-014: build from UI Design state tables and the layout inventory | UX Designer |

## 3. Query resolutions

| Decision needed | EQ | Outcome | Decided |
|---|---|---|---|
| Wireframe fidelity for approval-critical screens | EQ-001 | Resolved by DEC-014; build reference is the state tables plus layout inventory | 2026-12-07 |
| Applicable privacy law and employee-data obligations | EQ-002 | Resolved by DEC-015; deferred until before any real deployment | 2026-12-07 |
| Whether a separate HA environment is ever needed | EQ-003 | Out of R1 scope | 2026-11-29 |
| Draft DPP documents consumed | EQ-004 | Consumed as written; changes move the pin via the DPP | Open — ongoing |
| DPP gate beyond Foundation | EQ-005 | Resolved by DEC-013; review at M3 exit, target 2026-12-29 | 2026-12-07 |

EQ-006 is closed: DPP commit `23a3087` specifies all 24 tables, records composite tenant keys and defers monthly audit partitioning. WI-003 is no longer held by it. The DPP pin has since moved to `61993e2` for DEC-013 – DEC-015.

## 4. Decision

| | |
|---|---|
| **Outcome** | Go — Foundation now, the rest at the dated M3-exit review |
| **Work that may start** | WI-001 – WI-004 and WI-014 (repository and schema baseline, authentication, RBAC and tenant context, tenant isolation suite), matching the DPP gate "build may start on Foundation (auth, tenant, RBAC)" |
| **Work that waits, and for what** | WI-005 – WI-013 and WI-015 – WI-017 wait for the DPP review dated at M3 exit, target 2026-12-29 (DEC-013). Their design inputs are no longer blocked: EQ-001 is closed by DEC-014 |
| **Conditions** | The DPP gate blocking items are closed on the DPP side: DEC-014 (wireframes) and DEC-015 (privacy). The DPP pin moved to `61993e2`. EQ-004 remains open as ongoing tracking of draft inputs, and does not block any work item on its own |
| **Decided by / date** | Engineering Lead · 2026-12-07 (re-review after the DPP decision) |

> The remaining work starts only after the DPP review at M3 exit records its outcome. When it does, this review is repeated in light form and the date and outcome are added here.

## Completion Criteria

- [x] Every criterion has a result and evidence.
- [x] Each "Partial" or "Not met" has an `EQ-` or is a recorded condition.
- [x] The decision is not wider than the DPP Planning Readiness Review decision.
- [x] The decision and decider are recorded.
