---
name: clean-code-refactorer-incrementalement
description: Mener des refactorings progressifs et securises par les tests, en petites etapes reversibles, pour ameliorer le design sans interrompre la livraison. Utiliser ce skill quand le code fonctionne mais son architecture degrade la vitesse de changement ou la comprehension.
---

# Skill : refactoriser incrementalement

## Goal

Appliquer une strategie de nettoyage continue, guidee par les tests.

## When to use

Utiliser ce skill quand le design se degrade progressivement, que la dette ralentit les changements, ou quand une refonte large doit etre decoupee en petites etapes sures.

## Procedure

1. Lire `references/techniques.md`.
2. Definir un objectif de design mesurable (duplication, lisibilite, couplage, complexite).
3. Executer des micro-refactorings atomiques entre deux executions de tests.
4. Arreter l'ajout de features quand la dette bloque et prioriser le nettoyage.
5. Conserver un journal court des transformations effectuees.

## Sortie attendue

- Design ameliore sans rupture fonctionnelle.
- Historique de changements comprehensible.
- Dette technique reduite sur la zone cible.
