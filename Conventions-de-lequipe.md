# Conventions de l'équipe

- **GitFlow** : `main` et `develop` protégées par rulesets ; développement sur `feature/<numéro>-<sujet>`, `fix/...`, `release/...` et `hotfix/...`.
- **Commits** : commits atomiques au format Conventional Commits (`feat(...)`, `fix(...)`, `docs(...)`, `ci(...)`, `chore(...)`), nettoyés avec `git rebase -i develop` avant revue.
- **Pull Requests** : ciblage `develop` (ou `main` pour release/hotfix), mention `Closes #<numéro>`, revue obligatoire par un autre membre, et mention de l'IA dans la description si utilisée.