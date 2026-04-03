---
name: replace-me
description: Use this skill when you need a focused workflow for a repeatable task that benefits from explicit instructions, local references, or deterministic scripts.
---

# Skill: replace me

## Goal

Produce the intended output for one well-bounded task.

## When to use

- When the request maps to a repeatable workflow.
- When the agent benefits from domain-specific steps or validation.

## Inputs

- The user request
- The relevant local references, if any

## Procedure

1. Identify the required output and constraints.
2. Read only the references needed for this case.
3. Execute the workflow with the default path first.
4. Validate the output before finalizing.

## Validation

- Output format matches the expected shape.
- Missing information is called out explicitly.
- The result is actionable and not padded.
