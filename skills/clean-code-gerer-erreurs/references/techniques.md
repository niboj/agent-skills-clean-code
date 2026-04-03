# Techniques de gestion d erreurs

## Sources

- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/132-chapter-7-error-handling.md`
- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/133-use-exceptions-rather-than-return-codes.md`
- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/139-don-t-return-null.md`

## Regles

- Utiliser des exceptions plutot que des codes de retour opaques.
- Definir des exceptions selon le besoin de l'appelant.
- Ajouter du contexte actionnable dans le message d'erreur.
- Separer flux nominal et flux d'exception.
- Eviter de retourner ou passer `null` si un contrat plus sur existe.

## Smells cibles

- `if (code != 0)` partout.
- Capture large qui masque l'erreur reelle.
- `return null` sans contrat explicite.

## Checklist rapide

- L'appelant sait-il quoi faire a la reception de l'erreur ?
- Le log d'erreur contient-il le contexte minimal de diagnostic ?
- Le comportement sur entree invalide est-il teste ?
