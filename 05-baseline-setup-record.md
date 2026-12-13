---
id: PEOPLEOS-SDF-baseline-setup-record
title: Baseline Setup Record — PeopleOS
type: project-document
framework_type: template
status: draft
version: 1.2.0
owner: engineering-lead
profiles: [solo, team]
dpp_inputs: [technology-stack, architecture-overview, working-agreements]
feeds: [build-record, change-description]
sdf_version: 0.3.0
---

# Baseline Setup Record — PeopleOS

> Filled for this repository. The engineering baseline for the PeopleOS build. Technology choices are restated only as they are adopted; the source of truth for *why* is the DPP [Technology Stack](https://github.com/hyousaa/peopleos-dpp/blob/main/05-architecture/technology-stack.md).

## 1. Repository and structure

| Decision | Choice | Reason |
|---|---|---|
| Repository location | Separate code repositories `peopleos-be` and `peopleos-fe`, not this documentation set | DPP documents are pinned by commit, not copied; code history and document history move at different rates |
| Repository layout | Backend and frontend in separate repositories (ADR-0006); the backend is a modular monolith | The two sides have no shared build, toolchain or release cadence; split is at repository level only, no service extraction |
| Top-level structure | `peopleos-be`: `cmd/`, `internal/app`, `internal/platform`, `internal/shared`, `internal/modules/<module>/{domain,port,usecase,adapter}`, `migrations/`, `tests/`. `peopleos-fe`: `src/app`, `src/shared`, `src/features/<feature>/{domain,usecase,port,adapter}` | Mirrors the DPP Component Design module map and the Clean Architecture dependency rule in ADR-0006 |
| Branching | Trunk-based: short-lived branches, squash to `main` | Git Workflow standard; solo review |
| DPP documents | Separate repo [hyousaa/peopleos-dpp](https://github.com/hyousaa/peopleos-dpp), pinned by commit in the Intake Manifest | SDF rule: reference, do not copy |

## 2. Standards adopted

| SDF source | Value |
|---|---|
| SDF repository | https://github.com/RakhaYandra/sdf |
| SDF version or commit adopted | 0.3.0 (commit `b95c318`, `main` at 2026-12-07). Re-pinned from `698c99d`, which no longer resolves on the remote (history rewritten); `sdf-check --project` passes against this commit |

| Standard | Adopted as is / adapted | Deviations |
|---|---|---|
| [Coding conventions](coding-conventions.md) | Adopted as is | — |
| [Git workflow](git-workflow.md) | Adopted as is; trunk-based with squash | — |
| [Review standard](review-standard.md) | Adapted for solo: delayed self-review + merge-ready checklist | No second reviewer (RISK-07) |
| [Configuration management](configuration-management.md) | Adopted as is; lockfiles pinned | — |
| [Engineering security](engineering-security.md) | Adopted as is | — |
| [Engineering documentation](engineering-documentation.md) | Adopted as is | — |

## 3. Development environment

Prerequisites: Go 1.27.5+, Node 20+, Docker + Docker Compose, `golangci-lint`, `psql` client. The backend `go.mod` declares `go 1.27.5` because the patched dependency and standard-library versions require it.

Toolchain pinning uses `mise`. Install the static analyser with a pinned version so the Definition of Done check is reproducible: `mise use -g golangci-lint@2.15.0`. Remaining checks (`go`, `node`, `docker`) are satisfied by the version floors above.

Steps from a clean machine:

1. `git clone` the repository; checkout the pinned baseline revision.
2. `docker compose up -d db` — PostgreSQL 16 on `localhost:5432`.
3. From the `peopleos-be` root, `go mod download && make migrate-up` — forward-only migrations.
4. Clone `peopleos-fe` and run `npm ci` there (applies from the first UI work item, WI-017; until then the repository holds only a README and `.gitignore`, and no build is claimed).
5. `make test` (backend unit + integration) and `npm run test` (frontend) must pass.
6. `docker compose up` runs the full stack; open `http://localhost:8080`.

This matches the DPP Environment Strategy for the development environment (the only non-demo environment).

## 4. Configuration and secrets

Configuration is supplied per environment via environment variables (`.env` for local, never committed). Secrets — database password, session signing key — live only in the host environment or the secret store, never in the repository. `.env` and `*.local` are gitignored. This operationalises SR-004.

## 5. Dependencies

Declared in `go.mod`/`go.sum` and `package-lock.json`; all pinned. An upgrade is its own change with a test run (DPP Technology Stack §7), never incidental to a feature.

## 6. Build definition

From a clean state: `make build` produces a static Go binary and a Vite production bundle; `docker build` produces the release image. Images are tagged with the git short SHA. Nothing unpinned (`latest`) is permitted (DPP Technology Stack §7).

## 7. Automated checks

| Check | Runs when | Supports Done item |
|---|---|---|
| Build (`make build`) | Every change | Definition of Done: builds clean |
| Unit tests (`go test ./...`, `npm run test`) | Every change | Business rules implemented and tested |
| Integration tests with PostgreSQL | Every change | Repositories and transactions |
| Tenant isolation suite (WI-014) | Every change | MET-03, NFR-003 |
| Static analysis (`golangci-lint`, `eslint`) | Every change | Code quality bar |
| Secrets and dependency scan | Every change | SR-004, SR-008 |

## 8. Verification

- [x] A person who did not set up the baseline built it and ran every check using only this record.

> Solo project: the verification is a scripted clean-machine rebuild run by the author against this record, recorded in the Build Record. A second person is not available (RISK-07), and this is stated rather than pretended. Satisfied on 2026-12-13 by a fresh clone of `peopleos-be` at `2bf3805`, built with only this record and the [Build Record](06-build-record.md): build, unit, integration, isolation, lint, vulnerability and secrets checks all passed. The one deviation, a local gitleaks path, is recorded in BLD-001 §4.

## Completion Criteria

- [x] Every section is filled.
- [x] The section 8 verification method is stated, including the solo constraint.
- [x] Checks are mapped to the Definition of Done.
- [x] The SDF version or commit adopted is recorded.
