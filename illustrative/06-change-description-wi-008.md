---
id: PEOPLEOS-SDF-change-wi-008
title: Change Description — WI-008
type: project-document
framework_type: template
status: draft
version: 1.0.0
owner: developer
profiles: [solo, team]
dpp_inputs: [user-stories]
feeds: [build-record]
sdf_version: 0.3.0
---

# Change Description — WI-008: Request submission and ordered approval with decision integrity

> Filled for this repository. A worked example of the change body for the work item that carries the product's central claim (exactly one decision). Use this shape for every change.

```
Work item: WI-008
Implements: FR-005, US-014, US-016, US-017, US-018, AC-014.1, AC-016.1, AC-016.2,
            AC-016.3, AC-016.4, AC-016.5, AC-017.1, AC-017.2, AC-017.3, AC-018.1,
            AC-018.2, BR-016, BR-017, BR-018, BR-019, BR-020, BR-021, BR-022,
            NFR-005, NFR-006, ADR-0004, API-008, API-009, API-010

What changed
- Requests are submitted against the active workflow version and pinned to it (AC-014.1, AC-019.3).
- The active step is resolved to a concrete approver; only that approver may decide (AC-016.1, AC-016.4, BR-016).
- A decision writes one approval_history row and one audit event in the same transaction (AC-025.1, BR-021).
- Approval uses a unique (instance_id, step_order) constraint plus an optimistic lock, so concurrent submissions yield one decision and one 409 (AC-016.5, BR-022, NFR-006).
- Reject requires a non-empty reason (AC-017.1, AC-017.2, BR-019); a terminal request rejects further edits (BR-020).

How it was verified
- Unit: step resolution, self-approval refusal (BR-018), reason validation.
- Integration: two parallel approve requests with the same Idempotency-Key and If-Match → one 200, one 409 (TS-010).
- Transaction: a forced failure after the history write leaves no update and no audit row (AC-025.2).
- Evidence: CI run on change branch; the concurrency harness is deterministic (controlled interleaving), not timing-dependent.

Deviations and queries
- None. Ordering and approver rules follow ADR-0004 exactly (no conditions, no parallel branches).

Reviewer notes
- Migration: new unique index on approval_tasks(instance_id, step_order); backward-compatible.
- Instrumentation: emits EVT-007 (request_decision_recorded) after commit.
- Risk: the concurrency guard is the whole point of the change; read the integration test first (RISK-04).
- Rollback: revert the image; the index stays (harmless) or is dropped by a follow-up migration.
```

## Completion Criteria

- [x] Work item and DPP IDs are stated on the first two lines.
- [x] Verification evidence is stated.
- [x] Deviations, migrations, configuration and instrumentation are stated or marked none.
