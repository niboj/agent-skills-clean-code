# Techniques de nommage Clean Code

## Sources

- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/21-chapter-2-meaningful-names.md`
- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/301-names.md`
- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/302-n1-choose-descriptive-names.md`

## Regles

- Choisir des noms qui revelent l'intention.
- Eviter la desinformation et les distinctions inutiles.
- Utiliser des noms prononcables et recherchables.
- Eviter les encodages de type (Hungarian, prefixes membres) sauf convention projet explicite.
- Faire correspondre le niveau d'abstraction du nom avec le niveau de l'element nomme.

## Smells cibles

- `data`, `info`, `tmp`, `obj`, `mgr` sans contexte.
- Suffixes artificiels (`FooData`, `FooInfo`) pour distinguer des doublons.
- Noms qui cachent des effets de bord.

## Checklist rapide

- Le nom repond-il a "pourquoi cet element existe" ?
- Le nom est-il coherent avec le domaine metier ?
- Un lecteur nouveau peut-il comprendre sans commentaire ?
