# Techniques de refactoring incremental

## Sources

- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/190-chapter-12-emergence.md`
- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/229-chapter-14-successive-refinement.md`
- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/240-chapter-16-refactoring-serialdate.md`

## Regles

- Refactoriser par petits pas verifies en continu.
- Garder les tests verts a chaque etape.
- Eliminer la duplication en priorite.
- Ameliorer l'expressivite avant d'optimiser prematurement.

## Smells cibles

- Gros refactoring "big bang" non securise.
- Changements massifs sans filet de tests.
- Dette connue repoussee de sprint en sprint.

## Checklist rapide

- Chaque etape est-elle reversible ?
- Les tests couvrent-ils la zone modifiee ?
- Le code final est-il plus simple a expliquer que le code initial ?
