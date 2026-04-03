---
name: clean-code-nommer-intentions
description: Ameliorer la lisibilite du code en appliquant des conventions de nommage explicites pour variables, fonctions, classes et tests. Utiliser ce skill quand le code contient des noms vagues, ambigus, trompeurs, non prononcables, ou des abbreviations qui ralentissent la comprehension et la maintenance.
---

# Skill : nommer les intentions

## Goal

Produire des renommages qui rendent le code auto-explicatif sans changer le comportement.

## When to use

Utiliser ce skill quand des noms sont vagues, trompeurs, abbreviés, non recherchables, ou quand la lecture du code depend de commentaires explicatifs.

## Procedure

1. Lire `references/techniques.md`.
2. Identifier les noms ambiguës, generiques, encodes ou trompeurs.
3. Proposer un plan de renommage du plus sur vers le plus impactant.
4. Appliquer les renommages de maniere atomique avec verification de compilation/tests a chaque etape.
5. Harmoniser la nomenclature entre code de production et code de test.

## Sortie attendue

- Liste des renommages effectues avec justification courte.
- Code plus lisible avec intention explicite.
- Aucune regression fonctionnelle ou de tests.
