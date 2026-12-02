---
id: SDF-STD-engineering-security
title: Engineering Security Practices
type: project-document
framework_type: standard
status: experimental
version: 0.1.0
sdf_version: 0.3.0
---

# Engineering Security Practices

**Purpose.** Apply secure habits in everyday engineering. Security *requirements* (`SR-`, `PD-`, access control) are defined in DPP; this standard covers how engineers avoid introducing weaknesses. It is a practical baseline, not a compliance claim or a substitute for review by qualified security people.

**Levels.** *Core* rules are established engineering practice: follow them unless a recorded reason says otherwise. *Recommended* rules are suggestions that suit most projects; they are not mandatory.

## Rules

| # | Rule | Level |
|---|---|---|
| 1 | Implement every in-scope `SR-` item and the access rules in the DPP Access Control Matrix, with a work item and a test or review evidence | Core |
| 2 | Validate and encode all input at trust boundaries identified in the DPP Threat Model | Core |
| 3 | Enforce authentication and authorisation on the server side; never rely on the client | Core |
| 4 | Never log secrets or personal data (`PD-`); mask where needed | Core |
| 5 | Keep secrets out of source control and out of build output | Core |
| 6 | Use well-established libraries for cryptography and authentication; do not invent your own | Core |
| 7 | Keep dependencies updated; treat known vulnerabilities as defects with an owner | Core |
| 8 | Report a suspected weakness as a work item or, if serious, directly to the DPP security owner | Core |
| 9 | Review security-relevant changes with extra care (authentication, authorisation, data access, input handling, secrets) | Recommended |
| 10 | Run automated dependency and static analysis checks where available | Recommended |

## Limits

Obligations from laws, standards or contracts are determined in DPP (Compliance Assessment) with qualified advisers. SDF does not state what is legally required.