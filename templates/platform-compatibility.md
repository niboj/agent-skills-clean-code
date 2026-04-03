# Compatibility note

## Portable core

- `name` and `description` only
- `SKILL.md` plus optional support files

## Platform-specific options

- Claude-specific frontmatter:
- OpenCode optional frontmatter:
- Generic `.agents/skills/` placement:

## Decision

- Default to the portable core unless a platform-specific feature adds real value.

## Limits

- State clearly what will not work the same way across tools.
