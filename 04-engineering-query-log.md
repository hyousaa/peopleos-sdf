---
id: PEOPLEOS-SDF-query-log
title: Engineering Query Log — PeopleOS R1
type: template
status: draft
version: 1.0.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [prd]
feeds: [implementation-plan, engineering-intake-manifest]
---

# Engineering Query Log — PeopleOS R1

> Filled for this repository. Questions sent to the PeopleOS DPP owners during intake. Per SDF rules, engineering never resolves a conflict silently; a working assumption keeps unaffected work moving.

## Log

| ID | Date | Class | Raised by | DPP items | Question and impact | Working assumption (owner, date) | Status | Resolution (DEC-, document change) |
|---|---|---|---|---|---|---|---|---|
| EQ-001 | 2026-11-29 | Gap | Engineering Lead | S-05, S-06, S-07, UF-02, UF-03 | Wireframes are a draft inventory; what fidelity do the three approval-critical screens need before UI work (WI-017)? Blocks UI polish, not backend. | Build from the UI Design state tables (Engineering Lead, 2026-12-10) | open | — |
| EQ-002 | 2026-11-29 | Clarification | Engineering Lead | PD-001 – PD-008 | Which data-protection law applies and what employee-data obligations follow? Affects retention and rights handling only; no real data in R1. | Treat all data as synthetic; no real personal data in R1 (Product, before real deployment) | open | — |
| EQ-003 | 2026-11-29 | Gap | Engineering Lead | NFR-002, Environment Strategy | No production or HA environment exists. Does R1 require anything beyond a single demo host? Affects nothing in R1. | Single demo host is sufficient for the artifact (Engineering Lead, out of R1) | answered | Accepted as out of R1 scope; NFR-002 explicitly not claimed (DPP NFR §2) |

## Completion Criteria

- [x] Every query cites DPP IDs and states its impact.
- [x] Answered queries link to the DPP change or decision that resolved them.
- [x] No query remains open without an owner and a date.
