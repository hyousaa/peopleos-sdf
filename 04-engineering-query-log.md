---
id: PEOPLEOS-SDF-query-log
title: Engineering Query Log — PeopleOS R1
type: project-document
framework_type: template
status: draft
version: 1.2.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [prd]
feeds: [implementation-plan, engineering-intake-manifest]
sdf_version: 0.3.0
---

# Engineering Query Log — PeopleOS R1

> Filled for this repository. Questions sent to the PeopleOS DPP owners during intake. Per SDF rules, engineering never resolves a conflict silently; a working assumption keeps unaffected work moving.

## 1. Log

| ID | Date | Class | Raised by | DPP items | Question and impact | Working assumption (owner, date) | Status | Resolution (DEC-, document change) |
|---|---|---|---|---|---|---|---|---|
| EQ-001 | 2026-11-29 | Gap | Engineering Lead | S-05, S-06, S-07, UF-02, UF-03 | Wireframes are a draft inventory; what fidelity do the three approval-critical screens need before UI work (WI-017)? Blocks UI polish, not backend. | Build from the UI Design state tables and the Wireframe Spec layout inventory (Engineering Lead) | answered | Closed 2026-12-07 by DEC-014: state tables plus layout inventory are the build reference, high-fidelity wireframes deferred. WI-017 may start once its dependencies are integrated. |
| EQ-002 | 2026-11-29 | Clarification | Engineering Lead | PD-001 – PD-008 | Which data-protection law applies and what employee-data obligations follow? Affects retention and rights handling only; no real data in R1. | Treat all data as synthetic; no real personal data in R1 | answered | Closed 2026-12-07 by DEC-015: privacy obligations deferred until before any real deployment; R1 carries synthetic data only. Reopens if real or customer data enters any environment. |
| EQ-003 | 2026-11-29 | Gap | Engineering Lead | NFR-002, Environment Strategy | No production or HA environment exists. Does R1 require anything beyond a single demo host? Affects nothing in R1. | Single demo host is sufficient for the artifact (Engineering Lead, out of R1) | answered | Accepted as out of R1 scope; NFR-002 explicitly not claimed (DPP NFR §2) |
| EQ-004 | 2026-11-29 | Gap | Engineering Lead | Working Agreements, Planning Readiness Review, UI Design, Privacy Requirements, Integration Specification, Event Tracking Plan, Observability Strategy, Environment Strategy, Requirements Traceability Matrix, Release Plan | These DPP documents are consumed while `draft` or `in-review`. Content may still change. | Use the content as written; any change arrives through the DPP and moves the pin (Product Manager, 2026-12-10) | answered | Closed 2026-12-13: the pinned content is accepted as written. A change to any of the ten documents moves the DPP pin and triggers a re-check against this log; adopting drafts does not block Foundation exit |
| EQ-005 | 2026-11-29 | Change proposal | Engineering Lead | Planning Readiness Review §8, items 3.3 and 6.4 | The DPP gate is a conditional go for Foundation only, with items 3.3 and 6.4 blocking and the next review after M3. Engineering starts Foundation work only. Whether the remaining work may start after that review is a DPP decision. | Work beyond Foundation waits for the dated M3-exit review (Product Manager) | answered | Closed 2026-12-07 by DEC-013: gate reviewed at M3 exit, target 2026-12-29; items 3.3 and 6.4 closed by DEC-014 and DEC-015. Readiness Review §8 now reads Go with a dated next review. |
| EQ-006 | 2026-12-02 | Gap | Engineering Lead | Data Model §1, §4, §5; ADR-0003; ADR-0005; Authentication & Authorization | The Data Model specified columns for four tables only. WI-002 had to choose columns for the rest, add composite tenant foreign keys for isolation, and defer month partitioning of `audit_logs`. | Answered in DPP commit `23a3087`: the Data Model specifies all 24 tables from the verified schema baseline, records the composite tenant keys and defers partitioning explicitly (DEC-011). WI-002 choices are accepted. | answered | Closed 2026-12-02. WI-003 is no longer held. |

## 2. Dispatch outcomes

Each query was raised with the owner and answered in the DPP on the date below. The DPP record is the authority; this table only records that the answer landed and what changed.

| Query | Asked of | Ask | Raised | Answered | DPP change |
|---|---|---|---|---|---|
| Gate beyond Foundation (EQ-005) | Product Manager | Start Foundation (WI-001 – WI-004, WI-014) per the gate; record a date for the post-M3 DPP review so WI-005 – WI-013 and WI-015 – WI-017 have a defined entry point. | 2026-12-07 | 2026-12-07 | DEC-013: review at M3 exit, target 2026-12-29. Readiness Review §8 now Go with a dated next review |
| Wireframe fidelity (EQ-001) | UX Designer | Confirm the build reference for S-05/S-06/S-07: draft inventory or final wireframes before WI-017. | 2026-12-07 | 2026-12-07 | DEC-014: state tables plus layout inventory are the build reference; high-fidelity wireframes deferred. Readiness item 3.3 closed |
| Privacy deferral (EQ-002) | Product / Legal | Record explicitly that privacy obligations are deferred until before a real deployment, since R1 carries synthetic data only. | 2026-12-07 | 2026-12-07 | DEC-015: deferral recorded; readiness item 6.4 closed |
| Draft documents consumed (EQ-004) | Product Manager | Confirm the pinned drafts may be built against, with changes arriving only through a pin move. | 2026-12-13 | 2026-12-13 | Accepted 2026-12-13: the pinned content stands; any change moves the pin and reopens this check |

## 3. Engineering actions not blocked by a query

These are engineering decisions under the Baseline Setup Record, not DPP questions.

| Action | Reference | State |
|---|---|---|
| Create the `peopleos` code repository (separate from this documentation set) | Baseline Setup Record §1 | Done 2026-12-07 |
| Install and pin `golangci-lint@2.15.0` via `mise` | Baseline Setup Record §3 | Done 2026-12-07 |
| Re-pin the SDF commit in the Baseline Setup Record (`698c99d` no longer resolves) | Baseline Setup Record §2 | Done 2026-12-07 |

## Completion Criteria

- [x] Every query cites DPP IDs and states its impact.
- [x] Answered queries link to the DPP change or decision that resolved them.
- [x] No query remains open without an owner and a date.
