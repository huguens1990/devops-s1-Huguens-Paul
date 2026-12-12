# Charte de collaboration Git

Cette charte définit les bonnes pratiques de travail collaboratif appliquées dans le dépôt `devops-s1-Huguens-Paul`.

## 1. Convention de nommage des branches

- `main` : branche principale, toujours stable et vérifiée. Aucun développement direct n'y est effectué.
- `feature/<nom-court>` : développement d'une nouvelle fonctionnalité ou ajout documentaire (ex. `feature/charte-collaboration`).
- `fix/<nom-court>` : correction d'un bug ou d'une anomalie (ex. `fix/lien-readme`).
- `docs/<nom-court>` : mise à jour de documentation uniquement.
- Les noms de branches sont en minuscules, sans accents ni espaces (mots séparés par des tirets `-`).

## 2. Règles de commits

- **Commits atomiques** : chaque commit correspond à une seule intention logique et cohérente.
- **Messages explicites** : décrire clairement *quoi* et *pourquoi* en utilisant un préfixe conventionnel :
  - `feat:` pour une nouvelle fonctionnalité
  - `fix:` pour une correction
  - `docs:` pour la documentation
  - `chore:` pour la maintenance ou la configuration
- Exemple : `docs: ajouter la convention de nommage des branches et les regles de commits`.
- Toujours vérifier `git status` et `git diff --cached` avant de commiter, et ne jamais inclure de secrets ou de fichiers temporaires.


## 3. Critères de revue

Avant toute fusion dans `main`, la branche fait l'objet d'une revue (Pull Request sur GitHub ou relecture via `git diff main..feature/...`) vérifiant :

- La lisibilité et la clarté des fichiers ajoutés ou modifiés.
- Le respect de la convention de nommage des branches et des messages de commits.
- L'atomicité des commits (pas de changements hors sujet mélangés).
- L'absence totale de secrets, mots de passe, tokens ou fichiers inutiles.

## 4. Traitement des conflits

En cas de divergence ou de conflit lors d'une mise à jour ou d'une fusion :

1. Récupérer les dernières modifications de la branche principale (`git fetch origin` puis `git pull --rebase origin main` ou `git merge main`).
2. Identifier les fichiers en conflit avec `git status`.
3. Ouvrir chaque fichier concerné, résoudre manuellement les marqueurs (`<<<<<<<`, `=======`, `>>>>>>>`) en conservant la version cohérente.
4. Valider la résolution avec `git add <fichier>` puis finaliser (`git rebase --continue` ou `git commit`), vérifier le résultat et pousser.

## 5. Definition of Done (DoD)

Une tâche est considérée comme terminée lorsque :

- Tous les livrables attendus sont rédigés, complets et relus.
- Les changements sont découpés en commits atomiques avec des messages explicites.
- La branche de fonctionnalité a été publiée sur le dépôt distant (`origin`).
- Une revue a été effectuée et la fusion dans `main` est réalisée sans conflit.
- Un clone de vérification confirme que les fichiers et l'historique sont bien présents et exploitables.