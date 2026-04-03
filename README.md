# clean-code-agent-skills

Skill library for Codex and compatible runtimes, focused on software craftsmanship practices from `Clean Code: A Handbook of Agile Software Craftsmanship` by Robert C. Martin.

## Purpose

This repository packages a reusable set of clean-code skills that can be copied into `.agents/skills/`, `.claude/skills/`, or `.opencode/skills/`.

It keeps the original template structure, but the library is now centered on recurring refactoring and code-review tasks derived from the book:

- meaningful naming;
- small functions;
- cohesive classes;
- incremental refactoring;
- useful comments;
- disciplined error handling;
- code-smell reduction;
- readable, reliable unit tests.

The full Markdown extraction of the book is also stored locally under `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/` so the skills can rely on repository-local source material.

## Repository structure

```text
.
|-- AGENTS.MD
|-- README.md
|-- docs/
|   `-- skill-authoring-playbook.md
|-- evals/
|   `-- evals.json
|-- examples/
|   |-- derived-skills/
|   `-- raw-sources/
|-- references/
|   |-- agent-skills-spec-summary.md
|   |-- clean-code-skill-map.md
|   |-- naming-conventions.md
|   `-- platform-compatibility-matrix.md
|-- skills/
|   |-- clean-code-concevoir-tests-unitaires/
|   |-- clean-code-decouper-fonctions/
|   |-- clean-code-eliminer-odeurs-code/
|   |-- clean-code-gerer-erreurs/
|   |-- clean-code-nommer-intentions/
|   |-- clean-code-rediger-commentaires-utiles/
|   |-- clean-code-refactorer-incrementalement/
|   |-- clean-code-structurer-classes/
|   `-- _templates/
|-- templates/
|   |-- skill-minimal/
|   |-- skill-advanced/
|   |-- evals.json
|   `-- review-checklist.md
`-- utilities/
    |-- check_all_skills.py
    |-- check_skill.py
    |-- init_skill.py
    |-- install_codex_skills.py
    `-- install_opencode_skills.py
```

## Skill set

- `clean-code-nommer-intentions`
  Renaming guidance for variables, functions, classes, and tests.
- `clean-code-decouper-fonctions`
  Refactors long or mixed-responsibility functions into smaller intention-revealing units.
- `clean-code-structurer-classes`
  Restores cohesion, encapsulation, and SRP in classes that have drifted.
- `clean-code-rediger-commentaires-utiles`
  Removes noisy comments and preserves only context that code cannot express.
- `clean-code-gerer-erreurs`
  Makes failure paths explicit and keeps nominal flow readable.
- `clean-code-refactorer-incrementalement`
  Guides safe, test-backed refactoring in small reversible steps.
- `clean-code-eliminer-odeurs-code`
  Detects and prioritizes code smells before remediation.
- `clean-code-concevoir-tests-unitaires`
  Improves unit-test readability, speed, independence, and design feedback.

## Recommended workflow

1. Start from a concrete code smell, review finding, or refactoring pain point.
2. Select the narrowest matching skill under `skills/`.
3. Read the skill `SKILL.md`, then load its `references/techniques.md` if needed.
4. Apply the change in small, verifiable increments.
5. Validate with the repository utilities before publishing or copying the skill elsewhere.

## Validation

Check one skill:

```bash
python3 utilities/check_skill.py skills/clean-code-decouper-fonctions
```

Check all skills:

```bash
python3 utilities/check_all_skills.py
```

## Install targets

- Codex or generic Agent Skills: `.agents/skills/<skill-name>/`
- Claude Code: `.claude/skills/<skill-name>/`
- OpenCode: `.opencode/skills/<skill-name>/`

## Notes

- The library content is in French because the source skills in `~/.codex/skills` are French and the intended usage here is localized.
- The repository-level utilities and templates remain portable and can still be reused to add more clean-code skills later.
