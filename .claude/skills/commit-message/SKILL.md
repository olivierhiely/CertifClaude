---
name: commit-message
description: Rédige des messages de commit Git clairs et conformes aux bonnes pratiques (Conventional Commits). À utiliser quand l'utilisateur demande de rédiger, relire ou améliorer un message de commit.
---

# Messages de commit : bonnes pratiques

## Format

```
<type>(<portée optionnelle>): <résumé à l'impératif>

<corps optionnel : pourquoi, pas comment>

<pied optionnel : références, BREAKING CHANGE>
```

## Règles

1. **Résumé ≤ 50 caractères**, sans point final, à l'impératif ("add", pas "added").
2. **Ligne vide** entre le résumé et le corps.
3. **Corps encadré à ~72 caractères** : explique le *pourquoi* et le contexte.
4. **Un commit = un changement logique** (pas de mélange fix + refactor).
5. Référencer les tickets dans le pied : `Refs: PROJ-123`.
6. Ne jamais inclure de secrets, mots de passe ou données client.

## Types courants

| Type | Usage |
|------|-------|
| feat | Nouvelle fonctionnalité |
| fix | Correction de bug |
| docs | Documentation uniquement |
| style | Formatage, sans impact fonctionnel |
| refactor | Restructuration sans changement de comportement |
| perf | Amélioration de performance |
| test | Ajout ou correction de tests |
| build | Système de build, dépendances |
| ci | Configuration CI/CD |
| chore | Tâches diverses |

## Exemples

### Bons

```
feat(auth): add password reset by email
```

```
fix(api): return 404 when user does not exist

Previously the endpoint returned 500 because the lookup result
was dereferenced without a null check.

Refs: PROJ-482
```

```
refactor(orders): extract tax calculation into its own module
```

```
feat(api)!: remove deprecated /v1/users endpoint

BREAKING CHANGE: clients must migrate to /v2/users.
```

### Mauvais (à éviter)

| Message | Problème |
|---------|----------|
| `fix` | Aucune information |
| `update stuff` | Vague |
| `fixed the bug.` | Passé, point final, quel bug ? |
| `WIP` | Ne doit pas être dans l'historique partagé |
| `feat: add login, fix typo, update deps` | Plusieurs changements dans un commit |

## Procédure

1. Examiner le diff (`git diff --staged`).
2. Choisir le type et la portée.
3. Rédiger un résumé à l'impératif, puis un corps si le *pourquoi* n'est pas évident.
4. Vérifier : résumé ≤ 50 caractères, un seul changement logique, aucune donnée sensible.
