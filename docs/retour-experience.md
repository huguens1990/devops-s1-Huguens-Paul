# Retour d'expérience — Activité 1 : Git collaboratif

## Difficultés rencontrées

Deux difficultés se sont présentées durant cet atelier. D'abord, lors de la vérification du dépôt distant, j'ai saisi `git remote -v.` avec un point final, ce qui a provoqué l'erreur `error: unknown switch '.'`. Ensuite, lors du travail par branche, j'ai commité la première partie de la charte directement sur `main` avant de créer `feature/charte-collaboration`, puis ma branche locale `main` n'était pas encore synchronisée après la fusion sur GitHub.

## Méthode de résolution

Pour l'erreur de commande, j'ai lu le message d'aide affiché par Git et relancé `git remote -v` sans le point final. Pour l'état des branches, j'ai diagnostiqué la situation avec `git status`, `git branch -vv` et `git log --graph --oneline --all --decorate`, puis j'ai basculé sur `main` (`git switch main`) et récupéré la fusion via `git pull origin main`, avant de tout valider par un clone de vérification.

## Pratique DevOps retenue

Je retiens l'importance de la rigueur dans les commandes Git et du travail systématique sur des branches courtes avec des commits atomiques et des revues par Pull Request. Cette méthode protège `main`, clarifie l'historique et facilite la détection rapide des erreurs.