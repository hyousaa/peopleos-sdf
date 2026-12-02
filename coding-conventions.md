---
id: SDF-STD-coding-conventions
title: Coding Conventions
type: project-document
framework_type: standard
status: experimental
version: 0.1.0
sdf_version: 0.3.0
---

# Coding Conventions

**Purpose.** Keep code consistent, readable and safe to change, without prescribing a language or tool.

**Levels.** *Core* rules are established engineering practice: follow them unless a recorded reason says otherwise. *Recommended* rules are suggestions that suit most projects; they are not mandatory.

## Rules

| # | Rule | Level |
|---|---|---|
| 1 | Adopt one written style (naming, layout, structure) per language in the project and enforce it with an automated formatter or linter where one exists | Core |
| 2 | Names describe intent in the product's vocabulary (use the DPP glossary terms) | Core |
| 3 | Keep units small and single-purpose; avoid hidden coupling between modules | Core |
| 4 | Handle errors explicitly; never swallow them silently; fail with a useful message | Core |
| 5 | No secrets, credentials or personal data in code, tests, logs or examples | Core |
| 6 | Comments explain *why*, not *what*; remove dead and commented-out code | Core |
| 7 | Implement contracts as specified (API, data, integration). Any deviation goes through an `EQ-` | Core |
| 8 | Business rules (`BR-`) live in one place in the code, traceable by ID in a comment or test name | Recommended |
| 9 | Prefer boring, well-known approaches within the approved stack over clever ones | Recommended |
| 10 | Treat compiler, linter and test warnings as defects to fix or to waive with a reason | Recommended |

## Decide and Record (Baseline Setup Record)

Style guide per language, formatter and linter choices, module boundaries, error handling approach, logging conventions.

## Solo Adaptation

Pick an existing public style guide for the language, adopt its formatter, and do not write your own.