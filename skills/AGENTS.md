# AGENTS.md — SDF Skills

## Directory purpose

This directory contains reusable engineering capabilities as `SKILL.md` files. A skill is a procedure an AI agent can load and execute; it is not a replacement for the SDF workflow, standards or templates.

## Responsibilities

- Capture repeatable SDF procedures in one consistent format.
- Keep skills focused on reusable capabilities rather than duplicating full framework documents.
- Make each skill discoverable through this catalog and the root `AGENTS.md`.

## Contents

| Skill | Use when |
|---|---|
| [`intake-and-readiness/SKILL.md`](intake-and-readiness/SKILL.md) | Pinning DPP inputs, checking entry criteria and deciding whether engineering may start |
| [`implement-work-item/SKILL.md`](implement-work-item/SKILL.md) | Implementing, verifying and documenting one work item or defect fix |
| [`review-and-integrate/SKILL.md`](review-and-integrate/SKILL.md) | Reviewing a change and integrating approved changes safely |
| [`build-and-handoff/SKILL.md`](build-and-handoff/SKILL.md) | Producing a release-candidate build and QE handoff package |

## Selection criteria

1. Choose a skill by the workflow activity being performed, not by programming language.
2. Read this catalog and only the chosen `SKILL.md`; do not load all skills for one task.
3. Read the skill's referenced standards and templates when the procedure calls for them.
4. Pair a skill with one prompt from [`../prompts/AGENTS.md`](../prompts/AGENTS.md) when task-level instructions are needed.
5. If no skill covers the activity, use the workflow and standards directly. Do not create a new skill for a one-off task.

## Skill format

Every skill lives in its own directory as `SKILL.md` and contains:

- Frontmatter with `name` and `description` for portable skill discovery
- Skill name and description
- Purpose
- When to use
- Required inputs
- Execution procedure
- Applicable standards
- Expected outputs
- Validation criteria
- References

## Applicable standards

- [docs/01-principles.md](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/01-principles.md)
- [docs/02-workflow.md](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/02-workflow.md)
- [docs/04-dpp-integration.md](https://github.com/RakhaYandra/sdf/blob/dc904a6/docs/04-dpp-integration.md)

## Required references

Read the relevant standards, templates and DPP IDs named in the skill before executing it. Load the minimum context needed.

## Rules and constraints

1. Do not create a skill merely to increase the number of skills.
2. A skill represents a reusable capability with clear inputs, procedure, outputs and validation criteria.
3. Keep skills technology-agnostic and project-independent.
4. Do not copy entire workflow or standard documents; reference them.
5. Preserve the `SKILL.md` layout so tools that load skill directories can discover it and tools that do not can read it directly.
6. Validate structure and links with `python3 scripts/check-ai-docs`.

## Expected outputs

A skill change leaves the skill discoverable from this catalog, structurally valid and free of broken links.
