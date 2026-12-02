---
id: PEOPLEOS-SDF-query-log
title: Engineering Query Log — PeopleOS R1
type: project-document
framework_type: template
status: draft
version: 1.0.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [prd]
feeds: [implementation-plan, engineering-intake-manifest]
sdf_version: 0.3.0
---

# Engineering Query Log — PeopleOS R1

> Filled for this repository. Questions sent to the PeopleOS DPP owners during intake. Per SDF rules, engineering never resolves a conflict silently; a working assumption keeps unaffected work moving.

## Log

| ID | Date | Class | Raised by | DPP items | Question and impact | Working assumption (owner, date) | Status | Resolution (DEC-, document change) |
|---|---|---|---|---|---|---|---|---|
| EQ-001 | 2026-11-29 | Gap | Engineering Lead | S-05, S-06, S-07, UF-02, UF-03 | Wireframes are a draft inventory; what fidelity do the three approval-critical screens need before UI work (WI-017)? Blocks UI polish, not backend. | Build from the UI Design state tables (Engineering Lead, 2026-12-10) | open | — |
| EQ-002 | 2026-11-29 | Clarification | Engineering Lead | PD-001 – PD-008 | Which data-protection law applies and what employee-data obligations follow? Affects retention and rights handling only; no real data in R1. | Treat all data as synthetic; no real personal data in R1 (Product, before real deployment) | open | — |
| EQ-003 | 2026-11-29 | Gap | Engineering Lead | NFR-002, Environment Strategy | No production or HA environment exists. Does R1 require anything beyond a single demo host? Affects nothing in R1. | Single demo host is sufficient for the artifact (Engineering Lead, out of R1) | answered | Accepted as out of R1 scope; NFR-002 explicitly not claimed (DPP NFR §2) |
| EQ-004 | 2026-11-29 | Gap | Engineering Lead | Working Agreements, Planning Readiness Review, UI Design, Privacy Requirements, Integration Specification, Event Tracking Plan, Observability Strategy, Environment Strategy, Requirements Traceability Matrix, Release Plan | These DPP documents are consumed while `draft` or `in-review`. Content may still change. | Use the content as written; any change arrives through the DPP and moves the pin (Product Manager, 2026-12-10) | open | — |
| EQ-005 | 2026-11-29 | Change proposal | Engineering Lead | Planning Readiness Review §8, items 3.3 and 6.4 | The DPP gate is a conditional go for Foundation only, with items 3.3 and 6.4 blocking and the next review after M3. Engineering starts Foundation work only. Whether the remaining work may start after that review is a DPP decision. | Work beyond Foundation waits for the DPP review (Product Manager, after M3) | open | — |
| EQ-006 | 2026-12-02 | Gap | Engineering Lead | Data Model §1, §4, §5; ADR-0003; ADR-0005; Authentication & Authorization | The Data Model specified columns for four tables only. WI-002 had to choose columns for the rest, add composite tenant foreign keys for isolation, and defer month partitioning of `audit_logs`. | Answered in DPP commit `23a3087`: the Data Model specifies all 24 tables from the verified schema baseline, records the composite tenant keys and defers partitioning explicitly (DEC-011). WI-002 choices are accepted. | answered | Closed 2026-12-02. WI-003 is no longer held. |

## Completion Criteria

- [x] Every query cites DPP IDs and states its impact.
- [x] Answered queries link to the DPP change or decision that resolved them.
- [x] No query remains open without an owner and a date.
