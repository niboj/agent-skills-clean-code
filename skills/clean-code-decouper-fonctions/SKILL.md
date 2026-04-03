---
name: clean-code-decouper-fonctions
description: Refactoriser des fonctions trop longues ou confuses pour qu elles fassent une seule chose, au bon niveau d abstraction, avec des arguments minimaux et des effets de bord explicites. Utiliser ce skill quand des fonctions melangent logique metier, validation, I/O, conditions imbriquees ou duplication.
---

# Skill : decouper les fonctions

## Goal

Transformer des fonctions complexes en fonctions courtes, lisibles et testables.

## When to use

Utiliser ce skill quand une fonction melange plusieurs responsabilites, plusieurs niveaux d abstraction, trop d arguments, ou des effets de bord mal visibles.

## Procedure

1. Lire `references/techniques.md`.
2. Relever les fonctions qui violent "do one thing" ou qui mixent plusieurs niveaux d'abstraction.
3. Extraire des sous-fonctions nommees par intention et reduire le nombre d'arguments.
4. Supprimer les flag arguments et les branchements de selection quand possible.
5. Verifier par tests que le comportement est conserve.

## Sortie attendue

- Fonctions plus courtes avec responsabilite unique.
- Signature simplifiee et appels plus explicites.
- Couverture de tests intacte ou amelioree.
