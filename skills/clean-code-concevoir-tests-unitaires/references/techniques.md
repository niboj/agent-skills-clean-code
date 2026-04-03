# Techniques de tests unitaires Clean Code

## Sources

- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/151-chapter-9-unit-tests.md`
- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/152-the-three-laws-of-tdd.md`
- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/160-f-i-r-s-t.md`

## Regles

- Ecrire des tests lisibles et intentionnels.
- Preferer un concept par test; limiter les assertions confuses.
- Garantir FIRST.
- Refactoriser la suite de tests comme du code de production.
- Garder la suite executable localement et en CI sans ordre impose.

## Smells cibles

- Tests lents ignores en pratique.
- Tests qui cassent selon l'ordre d'execution.
- Tests "misc" qui couvrent trop de choses a la fois.

## Checklist rapide

- Le nom du test exprime-t-il clairement le comportement attendu ?
- Le test echoue-t-il pour une seule raison ?
- Le test est-il stable sur executions repetees ?
