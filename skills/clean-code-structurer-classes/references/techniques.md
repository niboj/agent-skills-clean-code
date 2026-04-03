# Techniques de structuration des classes

## Sources

- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/163-chapter-10-classes.md`
- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/167-the-single-responsibility-principle.md`
- `docs/clean_code_a_handbook_of_agile_software_craftsmanship_robert_c_martin/168-cohesion.md`

## Regles

- Maintenir une responsabilite principale par classe.
- Evaluer la cohesion avant d'ajouter de nouvelles methodes.
- Encapsuler les details de structure et de persistance.
- Organiser la classe pour la lecture (haut niveau vers detail).

## Smells cibles

- Classes "god object".
- Dependances transverses non necessaires.
- Donnees exposees sans invariants metier.

## Checklist rapide

- Le nom de la classe decrit-il une seule responsabilite ?
- Peut-on expliquer pourquoi la classe changerait avec une seule cause principale ?
- Les invariants sont-ils proteges par l'encapsulation ?
