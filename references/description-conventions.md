# Description conventions

Descriptions are the primary trigger surface for implicit skill loading.

## Required shape

Write descriptions as one compact paragraph that answers:

- what the skill does;
- when to use it;
- when not to use it, if false positives are likely;
- which artifacts or keywords are strong trigger signals.

## Recommended pattern

Use this pattern:

`Use this skill when you need to <task> for <artifact or outcome>, especially when <trigger signals>. Do not use it for <nearby but different tasks>.`

## Good trigger signals

- artifact names: `SKILL.md`, `evals.json`, `references/`, `scripts/`
- request shapes: "turn this into a skill", "improve triggering", "review this skill"
- expected outcomes: "bounded concept", "portable template", "activation tests"

## Anti-patterns

- topic-only descriptions
- descriptions that restate the folder name
- descriptions that mention only best practices with no concrete output
- descriptions that try to cover multiple unrelated tasks
