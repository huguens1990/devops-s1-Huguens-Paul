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