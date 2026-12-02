---
id: SDF-STD-configuration-management
title: Configuration Management
type: project-document
framework_type: standard
status: experimental
version: 0.1.0
sdf_version: 0.3.0
---

# Configuration Management

**Purpose.** Keep builds reproducible and environments consistent by controlling source, dependencies, configuration and secrets.

**Levels.** *Core* rules are established engineering practice: follow them unless a recorded reason says otherwise. *Recommended* rules are suggestions that suit most projects; they are not mandatory.

## Rules

| # | Rule | Level |
|---|---|---|
| 1 | Everything needed to build is in version control or recorded in the Baseline Setup Record | Core |
| 2 | Dependencies are declared explicitly and their versions are pinned or locked | Core |
| 3 | Configuration is separate from code and supplied per environment | Core |
| 4 | Secrets are never committed; they are supplied through a controlled mechanism and rotated if exposed | Core |
| 5 | A clean-state build is performed before every handoff | Core |
| 6 | Dependency updates are reviewed like code; known vulnerabilities are triaged | Core |
| 7 | Build output is versioned and traceable to a source revision (`BLD-`) | Core |
| 8 | Prefer few, well-maintained dependencies; record why each significant one is used | Recommended |
| 9 | Development environment can be recreated by script or written steps | Recommended |
| 10 | Keep environment parity with the DPP Environment Strategy; record differences | Recommended |

## Decide and Record

How versions are pinned, where configuration lives, how secrets are provided, the versioning scheme for builds, and the process for dependency updates.

## Solo Adaptation

A lock file, a configuration template without secrets, and a written "from zero to running" section are enough.