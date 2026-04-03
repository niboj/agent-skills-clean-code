---
name: clean-code-structurer-classes
description: Refactoriser les classes pour renforcer responsabilite unique, cohesion, encapsulation et separation des changements. Utiliser ce skill quand une classe accumule trop de roles, expose trop de details internes ou devient couteuse a faire evoluer.
---

# Skill : structurer les classes

## Goal

Construire des classes petites, coherentes et stables face au changement.

## When to use

Utiliser ce skill quand une classe accumule plusieurs raisons de changer, expose trop d etat interne, ou devient difficile a tester et a faire evoluer.

## Procedure

1. Lire `references/techniques.md`.
2. Cartographier les responsabilites reelles de la classe.
3. Extraire les responsabilites secondaires en nouvelles classes ou services.
4. Renforcer l'encapsulation et reduire l'exposition de details internes.
5. Verifier que l'assemblage final respecte SRP et reste testable.

## Sortie attendue

- Classes a responsabilite claire.
- Couplage reduit et cohesion accrue.
- Evolution plus sure et plus rapide.
