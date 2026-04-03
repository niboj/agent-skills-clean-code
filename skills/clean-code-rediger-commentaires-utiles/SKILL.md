---
name: clean-code-rediger-commentaires-utiles
description: Nettoyer les commentaires pour conserver uniquement ceux qui apportent une information non evidente (contexte, contrainte, risque) et supprimer les commentaires redondants, obsoletes ou trompeurs. Utiliser ce skill quand les commentaires masquent du code flou au lieu de clarifier l intention.
---

# Skill : rediger des commentaires utiles

## Goal

Faire du commentaire un complement de contexte, pas un substitut de code clair.

## When to use

Utiliser ce skill quand le code est surcharge de commentaires redondants, obsoletes, trompeurs, ou quand des commentaires compensent un design peu lisible.

## Procedure

1. Lire `references/techniques.md`.
2. Classer les commentaires en utiles, redondants, obsoletes, bruyants.
3. Supprimer d'abord les commentaires qui repetent le code.
4. Refactoriser le code pour rendre l'intention lisible sans commentaire.
5. Recrire uniquement les commentaires necessaires: pourquoi, contrainte, trade-off, exception.

## Sortie attendue

- Densite de commentaires plus faible mais plus pertinente.
- Code auto-documente par noms et structure.
- Commentaires restants a forte valeur de contexte.
