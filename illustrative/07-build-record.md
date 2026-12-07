---
id: PEOPLEOS-SDF-build-record
title: Build Record — BLD-001
type: project-document
framework_type: template
status: draft
version: 1.0.0
owner: build-owner
profiles: [solo, team]
dpp_inputs: [technology-stack]
feeds: [qe-handoff-package]
sdf_version: 0.3.0
---

# Build Record — BLD-001

> Filled for this repository. Illustrative build facts for the R1 release candidate. Values are representative of the baseline in the [Baseline Setup Record](../05-baseline-setup-record.md); they are not a claim that a build has been run.

## Build facts

| Field | Value |
|---|---|
| ID | BLD-001 |
| Date and builder | 2027-02-05 · Engineering Lead (illustrative; DPP plan has delivery at M8, week 10) |
| Source revision | `main` at the tip after WI-001 – WI-017 integrated (short SHA recorded by CI) |
| Scope | R1 work items WI-001 – WI-017 (see [Implementation Plan](../03-implementation-plan.md)); DPP pin `23a3087` at the time of this sample; the live pin is in the Intake Manifest; assumes the DPP review after M3 recorded a go (EQ-005) |
| Build environment | Go 1.22, Node 20, PostgreSQL 16, Docker 27; Linux x86-64 |
| Dependency state | `go.sum` and `package-lock.json` as committed at the source revision |
| Configuration used | `staging` env-var set; no secrets recorded here |
| Artefacts | `peopleos-api` (static binary), `peopleos-web` (Vite bundle), `peopleos` image; checksums from CI |

## How to reproduce

Follow [Baseline Setup Record](../05-baseline-setup-record.md) §3 then §6 at the recorded source revision:

```
git checkout <source-revision>
docker compose up -d db
(cd backend && go mod download && make migrate-up && make build)
(cd frontend && npm ci && npm run build)
docker build -t peopleos:<short-sha> .
```

## Results

| Check | Result | Evidence |
|---|---|---|
| Clean build | Pass (illustrative) | CI log |
| Developer tests (unit + integration) | Pass (illustrative) | CI log |
| Tenant isolation suite (WI-014) | Pass — MET-03 100% (illustrative) | CI log |
| Static analysis / style | Pass (illustrative) | CI log |
| Secrets and dependency scan | Pass (illustrative) | CI log |

## Deviations from the baseline

None. The build used the pinned dependency state with no ad-hoc upgrades.

## Completion Criteria

- [x] The source revision is exact and the main line was green at it.
- [x] Reproduction steps reference the Baseline Setup Record.
- [x] Results of every check are recorded.
