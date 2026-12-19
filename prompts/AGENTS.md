# AGENTS.md — SDF Structured Prompts

## Directory purpose

This directory contains reusable prompt templates for engineering activities in SDF. A prompt defines the role, context, inputs, instructions, constraints, output and validation criteria for one task. It does not replace SDF workflow or standards; it makes them actionable for an AI agent.

## Responsibilities

- Give agents a consistent structure for planning, analysis, implementation, review, refactoring, debugging and build work.
- Keep prompts modular across projects and technology stacks.
- Reference SDF standards, templates and DPP identifiers instead of duplicating them.

## Contents

| Prompt | Use when |
|---|---|
| [`requirements-analysis.md`](requirements-analysis.md) | Consuming DPP documents, checking entry criteria or raising `EQ-` |
| [`planning.md`](planning.md) | Turning an approved scope into an Implementation Plan and `WI-` items |
| [`implementation.md`](implementation.md) | Implementing one work item against cited DPP IDs |
| [`integration.md`](integration.md) | Integrating approved changes and verifying the combined main line |
| [`code-review.md`](code-review.md) | Reviewing a change against cited DPP items and SDF standards |
| [`refactoring.md`](refactoring.md) | Changing internal structure without changing behaviour or scope |
| [`debugging.md`](debugging.md) | Diagnosing and fixing a defect with evidence and regression coverage |
| [`build-validation.md`](build-validation.md) | Producing a reproducible build, validation evidence and QE handoff |

## Selection criteria

1. Match the prompt to the actual activity, not the file type.
2. Load one prompt at a time unless a task explicitly spans two activities.
3. Read the relevant directory `AGENTS.md`, standards and template before executing.
4. Pair the prompt with the matching skill in [`../skills/AGENTS.md`](../skills/AGENTS.md) when a reusable procedure is needed.
5. If the work item is unclear or DPP content conflicts, use `requirements-analysis.md` to raise an `EQ-` before continuing.

## Prompt structure

Every prompt has these sections:

1. `Role`
2. `Objective`
3. `Required context`
4. `Inputs`
5. `Instructions`
6. `Constraints`
7. `Expected output`
8. `Validation criteria`

Frontmatter records `id`, `title`, `type: prompt`, `status` and `version`.

## Applicable standards

- [docs/01-principles.md](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/01-principles.md)
- [docs/02-workflow.md](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/02-workflow.md)
- [docs/04-dpp-integration.md](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/04-dpp-integration.md)
- [standards/review-standard.md](../review-standard.md)

## Required references

Load only the SDF documentation, standard, template and project DPP items named in the prompt's *Required context*. Do not read every prompt for every task.

## Rules and constraints

1. Prompts must be reusable across projects and must not assume a language or tool.
2. Do not add a prompt without a recurring activity and clear validation criteria.
3. Do not copy full workflow or standard text into a prompt; link to the canonical source.
4. Keep prompts consistent with `docs/02-workflow.md` and `docs/04-dpp-integration.md`.
5. Validate prompt structure and links with `python3 scripts/check-ai-docs`.

## Expected outputs

A prompt change leaves all prompt files structurally valid, links resolving, and the catalog in this file aligned with the directory contents.
