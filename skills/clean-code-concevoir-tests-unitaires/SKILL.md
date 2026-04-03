---
name: clean-code-concevoir-tests-unitaires
description: Concevoir et refactoriser des tests unitaires lisibles, rapides et fiables qui servent de documentation executable. Utiliser ce skill quand la suite de tests est lente, fragile, difficile a lire, dupliquee, ou ne protege pas suffisamment les changements de design.
---

# Skill : concevoir des tests unitaires propres

## Goal

Construire une suite de tests qui accelere le changement au lieu de le freiner.

## When to use

Utiliser ce skill quand des tests unitaires sont lents, fragiles, couples, difficiles a lire, ou quand ils n aident plus a guider le design.

## Procedure

1. Lire `references/techniques.md`.
2. Evaluer la suite selon FIRST (Fast, Independent, Repeatable, Self-validating, Timely).
3. Refactoriser les tests pour clarifier la structure (setup/exercise/verify) et l'intention.
4. Reduire duplication et bruit via helpers ou DSL de test.
5. Isoler les tests couplés et supprimer les dependances d'ordre d'execution.

## Sortie attendue

- Tests plus rapides et deterministes.
- Scenarios lisibles comme documentation d'usage.
- Meilleure confiance pour refactoriser le code de production.
