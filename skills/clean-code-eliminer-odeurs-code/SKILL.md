---
name: clean-code-eliminer-odeurs-code
description: Identifier et traiter les code smells prioritaires (duplication, mauvais niveau d abstraction, couplage, code mort, conditionnels opaques, commentaires bruyants) avec un plan de remediation graduel. Utiliser ce skill quand il faut mener une revue de qualite ou preparer un plan de nettoyage technique oriente impact.
---

# Skill : eliminer les odeurs de code

## Goal

Detecter les odeurs les plus couteuses et appliquer des corrections avec priorisation par risque.

## When to use

Utiliser ce skill quand il faut faire un diagnostic de qualite, preparer un plan de nettoyage, ou prioriser des remediations avant un refactoring plus large.

## Procedure

1. Lire `references/techniques.md`.
2. Etablir un diagnostic des odeurs par categorie et severite.
3. Prioriser les remediations a fort ROI (lisibilite, bug risk, vitesse de changement).
4. Appliquer les corrections en lots petits et verifies.
5. Produire un plan de suivi pour les odeurs restantes.

## Sortie attendue

- Rapport d'odeurs priorise.
- Correctifs appliques sur les points critiques.
- Backlog de remediation restant avec ordre propose.
