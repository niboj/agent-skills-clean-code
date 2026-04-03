# Reference structure conventions

Keep references shallow and purpose-driven.

## Rules

- Prefer one `references/` directory per skill.
- Prefer 1 to 4 files in `references/` for most skills.
- Reference each file explicitly from `SKILL.md` with a reason to load it.
- Keep references one level deep from `SKILL.md`.
- Do not create nested topic trees unless the skill is genuinely large.

## Suggested file roles

- `scoping-framework.md`: framing and boundary rules
- `patterns.md`: reusable instruction or output patterns
- `compatibility.md`: platform-specific behavior and limits
- `checklist.md`: review or validation criteria

## What belongs in references

- decision tables
- output patterns
- detailed schemas
- example prompts
- compatibility notes

## What should stay in SKILL.md

- activation intent
- default workflow
- core steps
- validation loop
- clear navigation to references
