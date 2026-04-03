---
name: clean-code-gerer-erreurs
description: Structurer la gestion d erreurs avec exceptions explicites, contexte utile et flux nominal lisible, en evitant les codes de retour ambigus et les usages dangereux de null. Utiliser ce skill quand la logique d erreur est dispersee, silencieuse, ou difficile a raisonner en maintenance.
---

# Skill : gerer les erreurs proprement

## Goal

Rendre les erreurs predictibles, diagnostiquables et isolees du flux nominal.

## When to use

Utiliser ce skill quand le code cache les echecs, accumule des `null`, propage des codes de retour ambigus, ou rend le diagnostic d incident laborieux.

## Procedure

1. Lire `references/techniques.md`.
2. Inventorier les points d'echec (I/O, parsing, reseau, persistence, dependances externes).
3. Remplacer les codes de retour ambigus par des exceptions semantiques.
4. Enrichir les erreurs avec du contexte exploitable (parametres, identifiants, operation).
5. Elimininer les retours/passage de `null` non contractuels.
6. Couvrir le flux d'erreur critique par des tests.

## Sortie attendue

- Hierarchie d'erreurs plus claire.
- Flux nominal lisible sans defensive coding excessif.
- Diagnostics d'incident plus rapides.
