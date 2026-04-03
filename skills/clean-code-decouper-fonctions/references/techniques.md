# Techniques sur les fonctions

## Sources

- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/43-chapter-3-functions.md`
- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/255-functions.md`
- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/290-g30-functions-should-do-one-thing.md`

## Regles

- Faire une seule chose par fonction.
- Garder un seul niveau d'abstraction par fonction.
- Limiter les arguments; preferer 0-2 quand possible.
- Eviter les output arguments et les flag arguments.
- Favoriser les noms de fonction qui decrivent l'action reelle.

## Smells cibles

- Fonction > 30-40 lignes sans justification.
- `if/else` emboites avec responsabilites multiples.
- Parametres booleens de mode (`isX`, `doY`) qui changent le comportement.

## Checklist rapide

- La fonction peut-elle etre resumee en une phrase simple ?
- Les arguments sont-ils strictement necessaires ?
- Les effets de bord sont-ils visibles dans le nom ou l'API ?
