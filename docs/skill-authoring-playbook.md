# Skill Authoring Playbook

## Goal

Keep this repository focused on reusable Clean Code skills instead of turning it into a generic prompt collection.

## Authoring principles

- Start from a repeated refactoring or review problem.
- Keep one clean-code concern per skill.
- Make activation language explicit: "`Utiliser ce skill quand...`".
- Keep the procedure short enough to execute without interpretation drift.
- Move chapter notes, heuristics, and checklists into `references/`.

## Good candidates for new skills

- A recurring review comment that maps to one chapter theme.
- A refactoring pattern that is narrow enough to trigger reliably.
- A decision aid that improves code quality without depending on one codebase.

## Poor candidates

- Skills that mix many Clean Code topics at once.
- Language- or framework-specific recipes unless the scope is declared explicitly.
- General engineering advice that does not lead to observable code changes.

## Update workflow

1. Define the clean-code principle and non-goals.
2. Create or update the skill folder under `skills/`.
3. Add only the references needed to execute the workflow.
4. Validate with `python3 utilities/check_skill.py <skill-dir>`.
5. Re-run `python3 utilities/check_all_skills.py` for repository-wide safety.
