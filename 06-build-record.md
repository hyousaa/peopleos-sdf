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

---

# Build Record: PeopleOS R1 demonstration build (BLD-002)

| Field | Value |
|---|---|
| ID | BLD-002 |
| Date and builder | 2026-12-13, engineering lead (solo project, RISK-07); tagged `v1.0.0` on 2026-12-19 |
| Source revisions | `9b93d23` in `peopleos-be`; `d26f3fb` in `peopleos-fe`; DPP pin `32bee9d` |
| Scope | Full R1: WI-001 – WI-019, including notifications, audit read, dashboard, security limits, instrumentation, leave-type administration and the frontend |
| Build environment | Backend: Go 1.27.5, PostgreSQL 16, golangci-lint 2.15.0 in CI. Frontend: Node 20, Vite 5, TypeScript 5. Images built with Docker. |
| Artefacts | `peopleos-api` image (multi-stage, distroless runtime) and `peopleos-web` image (nginx plus static assets). Both built by CI, not published. |

## Checks

| Check | Result | Evidence |
|---|---|---|
| Backend `check` | Pass | CI run `50434420762`: build, unit, integration, isolation, lint, `govulncheck`, gitleaks, image build |
| Frontend `check` | Pass | CI run `50434424933` job `check`: `tsc --noEmit`, ESLint, 14 Vitest tests, production build, image build |
| One-command demo (native) | Pass | `scripts/demo.sh` (DEC-046): Postgres container, Go binaries, built web via `vite preview`; `/readyz` and proxy login 200 |
| Demo journeys and axe | Pass | Eight Playwright tests green locally, against the container stack and in CI run `50434424933` job `e2e`; axe no serious/critical violations on login and approvals. The leave journey also asserts an unread notification and marks it read |
| Performance smoke | Pass | Go smoke: 6000 requests at 50 rps for 2 minutes, 0 errors, p95 2 ms |
| Restore rehearsal | Pass | Dump before mutation, restore into `peopleos_restore`: counts matched (6/34/4); readyz and login 200 |
| Container `docker compose` path | Pass | `make demo-container` (DEC-049, runtime images) started the stack in 14 s; `/readyz` and proxy login 200; eight journeys green against it |
| Documentation checks | Pass | `sdf-check`: 0 errors, 0 warnings |

## Known limits

- The demo stack has not been run end to end by a second person; the author started the dev server and verified the build, but the compose journey is open.
- Playwright journey coverage beyond the login screen is pending the seeded CI job.
- No accessibility audit; the target remains intent (NFR-011), not conformance.
- No rollback rehearsal; the single demo environment is recreated.
- No production environment, no 24/7 support, no compliance certification.

## Open evidence

- External dashboards and alert wiring (MON-001 – MON-006 remain documented).
- No independent reviewer or full accessibility audit; both remain stated limits.

## Completion Criteria

- [x] The source revisions are exact and both main lines were green at them.
- [ ] Someone other than the builder reproduced the build. (Solo project; the open compose run is recorded above.)
- [x] Results of every available check are recorded.


---

## R1.1 addendum (2026-12-19)

| Field | Value |
|---|---|
| Scope | Audit hash chain and export (DEC-055), role matrix editor (DEC-056), request list and accessibility sweep (DEC-057), demo burst override (DEC-058) |
| Revisions | `978b6cd` in `peopleos-be`; `99d459c` in `peopleos-fe`; DPP `d3a7d3a` |
| Tag | `v1.1.0` |

| Check | Result | Evidence |
|---|---|---|
| Backend tests | Pass | CI run [50451205134](https://github.com/hyousaa/peopleos-be/actions/runs/50451205134): unit, integration (chain, tamper, export), isolation, lint, vuln, gitleaks |
| Chain verification | Pass | `GET /audit-logs/verify` on a fresh demo stack: `checked 2, ok true` |
| Export checksum | Pass | Exported CSV sha256 equals `X-Content-SHA256` (34 audit rows at the time of the smoke) |
| Frontend and journeys | Pass | CI run [50451085406](https://github.com/hyousaa/peopleos-fe/actions/runs/50451085406): typecheck, lint, unit tests, build, image, and nine Playwright tests (five journeys, login, request list, notification, axe sweep) |
| Container demo | Pass | Fresh runtime-image stack, seed and login |


---

## R1.2 addendum (2026-12-19)

| Field | Value |
|---|---|
| Scope | Role lifecycle and system-role immutability (DEC-059), HTTP tenant isolation proof (DEC-060), pre-chain audit visibility, perf baseline target (DEC-061) |
| Revisions | `1a39af9` in `peopleos-be`; `a7e9901` in `peopleos-fe`; DPP `4e7cf1f` |
| Tag | `v1.2.0` |

| Check | Result | Evidence |
|---|---|---|
| Backend CI | Pass | Run [50453218037](https://github.com/hyousaa/peopleos-be/actions/runs/50453218037): unit, integration (role lifecycle, tenant isolation HTTP, chain), isolation, lint, vuln, gitleaks |
| Frontend CI | Pass | Run [50453223452](https://github.com/hyousaa/peopleos-fe/actions/runs/50453223452): typecheck, lint, unit, build, image, 11 Playwright tests |
| Role lifecycle | Pass | Fresh stack: create role, toggle a permission, reload and confirm persistence, delete; system role has no edit controls |
| Tenant isolation | Pass | Two tenants with the same email: 409 ambiguous, 401 wrong slug, 404 cross-tenant employee, forged tenant query ignored, audit scoped |
| Pre-chain visibility | Pass | `verify` on the demo: `checked 39, unchained 0`; after one raw insert `unchained 1`; after cleanup `0` |
| Performance baseline | Pass | `make perf`: 3000 requests at 50 rps for 60 s, 0 errors, p95 1 ms on the demo host |


---

## Framework alignment addendum (2026-12-19)

| Field | Value |
|---|---|
| Scope | Adopt DPP `9b5b33f` navigation and prototype (DEC-063), adopt SDF `dc904a6` AGENTS/prompts/skills (DEC-064), move the DPP pin (DEC-065) |
| Revisions | DPP `4c4e0cd`; SDF documents only — no backend or frontend change |
| Tag | `v1.3.0` |

| Check | Result | Evidence |
|---|---|---|
| DPP AGENTS validation | Pass | Upstream `check-agents`: 2 AGENTS.md files, 0 errors |
| DPP links and metadata | Pass | Upstream `check-links` and `validate-metadata`: 0 errors, 0 warnings each |
| SDF project check | Pass | `sdf-check --project`: 7 identifier documents, 37 documents link-checked, 0 errors, 0 warnings |
| AI documentation check | Pass | `check-ai-docs`: 3 AGENTS.md, 8 prompts, 4 skills, 0 errors |
| Prototype browser check | Pass | No page errors or external requests; keyboard activation of the approval action; 480 px viewport shows no horizontal overflow |

---

## Navigation-local addendum (2026-12-19)

| Field | Value |
|---|---|
| Scope | Keep every `AGENTS.md` navigation file local and ignored in DPP, SDF, backend and frontend (DEC-066); move the DPP pin from `4c4e0cd` to `12278b6`; no requirement, API or data-model change |
| Revisions | DPP `8e3f907`; SDF documents only. The code repositories lose tracked navigation files without a runtime change |
| Local coverage | Every working folder in each repository has a short local `AGENTS.md`; generated and tooling folders are excluded. Remote trees contain none |
| Checks | Pass in the working copy where the local navigation files remain: `sdf-check --project` (45 documents link-checked, 0 errors, 0 warnings), `check-ai-docs` (11 AGENTS.md, 0 errors), DPP `check-links` and `validate-metadata` (0 errors, 0 warnings each) |

---

## R1.1 hardening addendum (2026-12-19)

| Field | Value |
|---|---|
| Scope | WI-020 restricted runtime audit role, WI-021 TS-040 role matrix, WI-022 SQL out of usecases; DPP pin `58b9c95` with ADR-0007 and DEC-067 |
| Backend revisions | `f762990`, `47a4c65`, `8c36242` in `peopleos-be`; frontend unchanged |
| Checks | `make check` green locally; CI run `50485903125` green at `8c36242`. The check job covers build, unit, integration, isolation, lint, `govulncheck` and gitleaks |
| Runtime proof | Demo compose with the API on `peopleos_app`; `/readyz` 200, seeded admin login 200 and one audit row inserted. A direct `UPDATE` on `audit_logs` is denied to the runtime role |
| Boundary proof | No `SELECT`, `INSERT`, `UPDATE` or `DELETE` in `internal/modules/*/usecase` or `port`. The TS-040 suite covers every route with a declared permission, plus dashboard and notifications, across five role profiles |
| Release tag | Not cut in this change; existing repository tags are already above the R1 baseline |


---

## WI-023 addendum (2026-12-19)

| Field | Value |
|---|---|
| Scope | JSON contract tests, route-level error boundary, journey cleanup (DEC-069 – DEC-071) |
| Revisions | `1e374f6` in `peopleos-be`; `98eb21b` in `peopleos-fe`; DPP `cc4fa33` |
| Tag | `v1.2.1` (code) |

| Check | Result | Evidence |
|---|---|---|
| Backend CI | Pass | Run [50628557171](https://github.com/hyousaa/peopleos-be/actions/runs/50628557171): unit, integration, isolation, lint, vulnerability and secrets |
| Backend contract tests | Pass | Empty list payloads decode as arrays; a role without grants returns `[]`; catalogue decodes with lower-case keys; verify exposes `unchained` |
| Backend suite | Pass | Unit, integration, isolation and lint with 0 issues |
| Frontend unit tests | Pass | 16 Vitest tests, including the error-boundary fallback and null permission mapping |
| Frontend CI | Pass | Run [50628563592](https://github.com/hyousaa/peopleos-fe/actions/runs/50628563592): typecheck, lint, unit tests, build, image and Playwright |
| Frontend build and lint | Pass | `tsc --noEmit`, ESLint and the production build |
| Journey repeatability | Pass | Fresh stack; the full Playwright suite passed twice consecutively without a database reset (11 passed, 1 screenshot spec skipped each run) |
| Journey cleanup | Pass | The role and leave created by a journey are removed in `afterEach`; J4 cancels its approved leave |
