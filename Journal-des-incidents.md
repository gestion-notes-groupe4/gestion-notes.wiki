# Journal des incidents

Ce journal consigne chaque incident rencontré pendant le projet : ce qu'on a constaté, comment on l'a diagnostiqué (avec les commandes), comment on l'a corrigé, et ce qu'on en retient.

| N° | Date | Incident | Gravité | Correction |
|---|---|---|---|---|
| 1 | 1er déc. 2026 | Régression : les ex aequo ne sont plus triés par ordre alphabétique | Moyenne (résultat faux, sans plantage) | PR #32, issue #2 |
| 2 | 1er déc. 2026 | Conflit de fusion entre #28 (moyenne pondérée) et #30 (moyenne vide) | Faible | Rebase de `fix/1-moyenne-vide` |
| 3 | 1er déc. 2026 | Issues restées ouvertes alors que leur PR était fusionnée | Faible | Fermeture manuelle |

---

## Incident 1 : les ex aequo ne sont plus classés par ordre alphabétique

**Constat.** Deux étudiants avec la même moyenne apparaissaient dans un ordre quelconque au lieu de l'ordre alphabétique attendu. Le comportement existait dans la première version du classement (`8288de8`), il avait donc été cassé plus tard.

**Diagnostic avec `git bisect`.** Pour savoir quel commit avait introduit le défaut, nous avons écrit un test des ex aequo **hors du dépôt** (pour qu'il ne soit pas versionné et ne gêne pas le changement de commit), puis laissé Git chercher seul :

```
git bisect start
git bisect bad  HEAD
git bisect good 8288de8
git bisect run python -m pytest -q <chemin_du_test_hors_depot>
git bisect reset
```

`bisect` procède par dichotomie : à chaque étape il se place au milieu de l'intervalle, lance le test, et élimine la moitié des commits. Il a désigné le commit **`a311c00`** (« refactor: tri plus lisible du classement »), dont le message annonçait un simple nettoyage mais qui avait supprimé le critère de départage alphabétique dans `gestion_notes/classement.py`.

**Correction.** Branche `fix/2-ex-aequo` depuis `develop`. Le tri est rétabli avec deux critères : moyenne décroissante, puis nom croissant.

```python
lignes.sort(key=lambda ligne: (-ligne[1], ligne[0]))
```

Un test de non-régression (`tests/test_classement.py`) vérifie les ex aequo. La PR #32 cite le commit fautif `a311c00`, a passé la CI et a été relue avant la fusion dans `develop`.

**Leçon.** Un commit « refactor » peut changer le comportement : seul un test le détecte. Le test des ex aequo est maintenant dans la suite et protège ce comportement.

---

## Incident 2 : conflit entre les PR #28 et #30

**Constat.** Après la fusion de #28 (moyenne pondérée), la PR #30 (moyenne d'une liste vide) est devenue « en conflit » : les deux modifiaient la fonction `moyenne` dans `gestion_notes/notes.py`.

**Résolution.**

```
git switch fix/1-moyenne-vide
git fetch origin
git rebase origin/develop
# conflit dans notes.py : on garde la pondération de #28
# et on place le contrôle « liste vide » avant tout calcul
git add gestion_notes/notes.py
git rebase --continue
```

La branche est ensuite repoussée avec `--force-with-lease` (jamais `--force`, et uniquement sur notre propre branche, pour ne pas écraser le travail d'un autre). L'approbation ayant sauté après la réécriture de l'historique, la PR a été relue puis approuvée de nouveau.

**Leçon.** Rebaser réécrit les commits : une approbation donnée avant ne vaut plus pour le nouveau contenu, c'est voulu.

---

## Incident 3 : issues non fermées après la fusion

**Constat.** Les issues #3, #8 et #10 restaient ouvertes alors que leurs PR étaient fusionnées.

**Cause.** GitHub ferme automatiquement une issue grâce à « Closes #n » **seulement quand la PR est fusionnée dans la branche par défaut** (`main`). Nos PR visent `develop`, la fermeture automatique ne se déclenche donc pas.

**Correction.** Fermeture manuelle, avec un commentaire qui renvoie vers la PR. Pour les issues dont le travail part avec la release, la fermeture se fait au moment de la fusion dans `main`.

**Leçon.** Avec GitFlow, le suivi des issues demande une vérification manuelle (et le tableau Projects doit refléter l'état réel).

---

## Modèle pour un prochain incident

```
## Incident N : <titre court>

**Constat.** Ce qu'on observe, depuis quand, qui l'a signalé.
**Diagnostic.** Commandes exécutées (git bisect, git log -L, git blame...), cause identifiée.
**Correction.** Branche (fix/ ou hotfix/), PR, commit, tag éventuel (v1.0.1).
**Leçon.** Ce qu'on change pour que cela n'arrive plus.
```
