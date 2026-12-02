---
id: SDF-CHK-build-ready
title: Build-Ready Checklist
type: project-document
framework_type: checklist
status: experimental
version: 0.1.0
sdf_version: 0.3.0
---

# Build-Ready Checklist

Use before producing a release candidate build.

- [ ] All in-scope work items are integrated, deferred with a reason, or dropped
- [ ] Main line builds and its automated checks pass
- [ ] Build is made from a clean state at a recorded revision
- [ ] Dependencies are locked and configuration contains no secrets
- [ ] Build Record (`BLD-`) is complete and reproducible by someone else
- [ ] Instrumentation in scope (`EVT-`, `MON-`) is implemented
- [ ] Known issues and deviations are listed