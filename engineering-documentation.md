---
id: SDF-STD-engineering-documentation
title: Engineering Documentation
type: project-document
framework_type: standard
status: experimental
version: 0.1.0
sdf_version: 0.3.0
---

# Engineering Documentation

**Purpose.** Keep the documentation engineers need to build, run and change the software, without duplicating DPP.

**Levels.** *Core* rules are established engineering practice: follow them unless a recorded reason says otherwise. *Recommended* rules are suggestions that suit most projects; they are not mandatory.

## What Engineering Documents

| Document | Content | Home |
|---|---|---|
| Setup and build | How to get from zero to a running build | Baseline Setup Record |
| Change descriptions | What each change implements and how it was verified | Change description (pull request) |
| Code-level documentation | Public interfaces and non-obvious decisions | Next to the code |
| Operational notes for QE | Configuration, data, environment notes | QE Handoff Package |

## Rules

| # | Rule | Level |
|---|---|---|
| 1 | Do not restate DPP content; link by ID and version | Core |
| 2 | Update documentation in the same change that alters behaviour | Core |
| 3 | A decision that changes behaviour, architecture or scope is a DPP matter (`EQ-`), not a code comment | Core |
| 4 | Keep documentation next to what it describes; keep it short and exact | Recommended |
| 5 | Follow the DPP naming and frontmatter conventions for any SDF document you add to a project | Recommended |