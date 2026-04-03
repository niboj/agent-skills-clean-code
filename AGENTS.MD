# AGENTS

## Portee

Ces instructions s appliquent a tout le depot.

## Objectif du depot

- Maintenir une bibliotheque de skills inspirees de `Clean Code` de Robert C. Martin.
- Fournir des skills portables, simples a copier dans un runtime compatible Agent Skills.
- Garder un lien explicite entre chaque skill, les principes Clean Code qu elle couvre, et les cas d usage concrets de refactoring.

## Regles de travail

- Avant de modifier un skill, lire son `SKILL.md` et son `references/techniques.md` s il existe.
- Preserver le perimetre de chaque skill: une seule famille de decisions de conception par dossier.
- Preferer des instructions courtes, observables et actionnables.
- Ne pas introduire de dependance a un framework ou a un langage dans un skill qui doit rester generaliste.
- Utiliser `references/` pour les details de doctrine; garder `SKILL.md` concis.

## Alignement Clean Code

- Relier les changements a un principe identifiable: nommage, petite fonction, classe cohesive, commentaire utile, gestion d erreurs, tests, refactoring, code smells.
- Eviter les conseils vagues. Chaque skill doit aider a prendre des decisions de code immediatement applicables.
- Si une recommandation depend fortement du contexte du langage, expliciter cette limite plutot que de generaliser.

## Validation minimale

- Verifier que le nom du dossier correspond au frontmatter `name`.
- Verifier que la `description` dit clairement quand utiliser le skill.
- Verifier la presence des sections `## Goal`, `## When to use`, `## Procedure`.
- Verifier que les chemins cites existent.
- Executer `python3 utilities/check_all_skills.py` avant remise quand des skills ont ete modifiees.
