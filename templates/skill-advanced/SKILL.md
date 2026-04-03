---
name: replace-me
description: Use this skill when you need to produce a consistent, high-quality artifact in a domain with local rules, reusable references, and optional scripted validation.
---

# Skill: replace me

## Goal

Produce a reusable result for a specific task with clear defaults and validation.

## When to use

- When the task benefits from a defined workflow.
- When output quality depends on local conventions or references.
- When validation should happen before completion.

## Inputs

- The user request
- Required source artifacts
- Relevant files under `references/`, `assets/`, or `scripts/`

## Workflow

Progress:
- [ ] Identify the target artifact and minimum completion criteria
- [ ] Load only the relevant references
- [ ] Produce a first pass using the default path
- [ ] Run validation
- [ ] Fix issues and re-run validation if needed

## Procedure

1. Confirm the requested artifact, scope, and constraints.
2. Read the references that directly affect the workflow.
3. Use the default path unless the request or context requires a variant.
4. Keep assumptions explicit and minimal.
5. Validate the result against the checklist or script before finalizing.

## Validation

- Required sections are present.
- Facts and assumptions are separated.
- The output is usable without restating the prompt.
- Any optional tools or dependencies are documented.

## Escalation cases

- Missing critical inputs
- Conflicting source material
- Required tools unavailable
