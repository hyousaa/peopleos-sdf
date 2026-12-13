---
id: PEOPLEOS-SDF-build-record
title: Build Record — PeopleOS R1 Foundation
type: project-document
framework_type: template
status: draft
version: 1.0.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [technology-stack]
feeds: [qe-handoff-package]
sdf_version: 0.3.0
---

# Build Record: PeopleOS R1 Foundation

> Filled for this repository. Records the facts needed to reproduce the Foundation build in `peopleos-be`, including the DEC-022 login change. It is a real record, not the illustrative sample under [`illustrative/`](illustrative/).

## 1. Build facts

| Field | Value |
|---|---|
| ID | BLD-001 |
| Date and builder | 2026-12-13, engineering lead (solo project, RISK-07) |
| Source revision | `2bf38053f62af546ebdd6414d0fd14c3beb836ee` in `hyousaa/peopleos-be` (`main`) |
| Scope | WI-001 – WI-004, WI-014 (Foundation), plus the DEC-022 login tenant resolution and the readiness/secret changes recorded with it |
| Build environment | Linux amd64; Go 1.27.5; PostgreSQL 16 (`postgres:16` container); golangci-lint 2.15.0; Node not required (no frontend build yet) |
| Dependency state | `go.mod` / `go.sum` at the source revision; no `latest` references |
| Configuration used | `make` defaults: `TEST_DATABASE_URL` and `TEST_ISOLATION_DATABASE_URL` point at the local `peopleos_test` and `peopleos_iso_test` databases. No secrets are recorded here |
| Artefacts | Binary built from source but not archived; `make build` produces it on demand. No image is published for this build |

## 2. How to reproduce

From a clean state, following the [Baseline Setup Record](05-baseline-setup-record.md):

1. Clone `peopleos-be` and check out `2bf38053f62af546ebdd6414d0fd14c3beb836ee`.
2. `docker compose up -d db` and wait for `pg_isready`.
3. `make build`.
4. `make test-unit`.
5. `make test-integration` and `make test-isolation` (both reset their own databases through the migration runner).
6. `make lint`, `make vuln`, `make secrets`.

## 3. Results

| Check | Result | Evidence |
|---|---|---|
| Clean build | Pass | `go build ./...` in a fresh clone of the revision |
| Developer tests | Pass | `make test-unit` — every package reports `ok` |
| Integration checks | Pass | `make test-integration` — 16.6 s, including the new ambiguous-email login case |
| Tenant isolation | Pass | `make test-isolation` — 1.1 s |
| Static analysis | Pass | `golangci-lint run ./...` — 0 issues |
| Vulnerability scan | Pass | `govulncheck ./...` — no vulnerabilities found |
| Secrets scan | Pass | `gitleaks detect` — 11 commits scanned, no leaks found |

## 4. Deviations from the baseline

- `make secrets` exits non-zero when `gitleaks` is not on `PATH`, because `scripts/check-secrets.sh` only falls back to the repository-local `bin/gitleaks`, which is gitignored and therefore absent in a clean clone. The scan above was run with that pinned binary against the clone. In CI the scan is provided by the gitleaks action, so the check is not skipped there.
- The revision was verified first as `482bcfa`, then amended to strip a spurious co-author trailer. The amended commit `2bf3805` has an identical tree (`1db4253`), so the results above apply unchanged.
- The clean-machine rebuild was performed by the author in a fresh clone, not by a second person. This is the substitute recorded in [Baseline Setup Record](05-baseline-setup-record.md) §8 for a solo project (RISK-07); it is stated rather than presented as independent verification.

## Completion Criteria

- [x] The source revision is exact and the main line was green at it.
- [ ] Someone other than the builder reproduced or can reproduce the build from this record. (Solo project: no second person is available. The author's fresh-clone rebuild is recorded in §4 instead.)
- [x] Results of every check are recorded.
