# Techniques sur les commentaires

## Sources

- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/73-chapter-4-comments.md`
- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/245-chapter-17-smells-and-heuristics.md`
- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/246-comments.md`

## Regles

- Preferer du code expressif a des commentaires explicatifs.
- Garder les commentaires qui documentent une intention non visible dans le code.
- Supprimer les commentaires obsoletes ou "commented out code".
- Eviter les en-tetes de bruit qui dupliquent signature et types.

## Smells cibles

- Commentaires redondants ligne par ligne.
- TODO anciens sans action.
- Blocs de code commentes en "archive".

## Checklist rapide

- Le commentaire explique-t-il "pourquoi" plutot que "quoi" ?
- Peut-on remplacer ce commentaire par un meilleur nom ou une extraction ?
- Le commentaire est-il toujours vrai apres la derniere modification ?
