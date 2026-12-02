---
id: SDF-CHK-qe-handoff
title: QE Handoff Checklist
type: project-document
framework_type: checklist
status: experimental
version: 0.1.0
sdf_version: 0.3.0
---

# QE Handoff Checklist

Use before handing a build to quality engineering. Details: [handoff criteria](https://github.com/RakhaYandra/sdf/blob/main/docs/04-dpp-integration.md#8-sdf-to-qe-handoff-criteria).

- [ ] Identity: `BLD-` record, source revision, reproduction steps
- [ ] Scope: every in-scope AC mapped to a work item with a status
- [ ] Verification evidence for developer-level checks and integration
- [ ] Known issues, deviations and unfinished items listed with references
- [ ] Test support: configuration, data, environment notes
- [ ] Instrumentation list (`EVT-`, `MON-`)
- [ ] Open `EQ-` items and impact
- [ ] Main line was green at the build revision
- [ ] Exceptions recorded with an accepter