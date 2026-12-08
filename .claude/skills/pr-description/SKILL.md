---
name: pr-description
description: Rédige des descriptions de pull request claires et complètes (contexte, changements, tests, risques). À utiliser quand l'utilisateur demande de rédiger, relire ou améliorer le titre ou la description d'une PR.
---

# Descriptions de pull request : bonnes pratiques

## Procédure

1. **Analyser les changements** : `git log` et `git diff` par rapport à la branche cible.
2. **Identifier le but** : quel problème est résolu, et pourquoi maintenant ?
3. **Rédiger le titre** puis la description avec le modèle ci-dessous.
4. **Relire** : un relecteur qui découvre le sujet peut-il comprendre sans lire le code ?

## Titre

- Même format que les commits : `<type>(<portée>): <résumé à l'impératif>`.
- 70 caractères maximum, sans point final.
- Inclure la référence du ticket si elle existe : `feat(auth): add password reset (PROJ-123)`.

## Modèle de description

```
## Contexte
<Pourquoi ce changement ? Problème ou besoin, lien vers le ticket>

## Changements
- <Changement principal 1>
- <Changement principal 2>

## Comment tester
1. <Étape reproductible>
2. <Résultat attendu>

## Risques et impacts
<Migrations, changements d'API, rétrocompatibilité, déploiement, retour arrière>

## Captures d'écran (si changement visuel)
<Avant / Après>

## Checklist
- [ ] Tests ajoutés ou mis à jour
- [ ] Documentation mise à jour
- [ ] Aucun secret ni donnée client dans le code ou les logs
```

## Règles

1. Expliquer le **pourquoi** avant le **quoi** : le diff montre déjà le quoi.
2. Une PR = un sujet. Si la description a besoin de « et » plusieurs fois, la PR est probablement trop large.
3. Indiquer **comment tester**, avec des étapes reproductibles.
4. Signaler explicitement les **risques** : migrations, changements incompatibles, zones sensibles.
5. Dire ce qui est **hors périmètre** ou prévu dans une PR suivante.
6. Signaler les points sur lesquels un avis est particulièrement attendu.
7. Lier les tickets avec `Closes PROJ-123` ou `Refs PROJ-123`.

## Exemples

### Bon

```
Titre : fix(api): return 404 when user does not exist (PROJ-482)

## Contexte
L'endpoint GET /users/{id} renvoyait une erreur 500 quand l'ID n'existait
pas, car le résultat de la recherche était utilisé sans vérification.
Cela déclenchait des alertes inutiles côté supervision.

## Changements
- Retour d'un 404 avec un message explicite si l'utilisateur est absent
- Ajout de tests pour l'ID inexistant et l'ID invalide

## Comment tester
1. Lancer `pytest tests/api/test_users.py`
2. Appeler GET /users/999999 : réponse attendue 404

## Risques et impacts
Aucun changement de contrat pour les cas existants. Les clients qui
géraient le 500 comme « introuvable » devront gérer le 404.

Closes PROJ-482
```

### Mauvais (à éviter)

| Description | Problème |
|-------------|----------|
| `fix bug` | Aucun contexte |
| `Voir le ticket` | Le relecteur doit chercher l'information ailleurs |
| Liste brute des fichiers modifiés | Redondant avec le diff |
| `WIP, ne pas relire` | À ouvrir en brouillon (draft), pas en PR prête |
| Aucune étape de test | Le relecteur ne sait pas comment vérifier |

## Rappels

- Ne jamais inclure de secrets, de noms de clients ou de données personnelles dans la description.
- Distinguer les faits (ce que fait le code) des hypothèses ou opinions.
- Pour les sujets réglementaires (RGPD, par exemple), mentionner la consultation du DPO ou de l'équipe Compliance plutôt que de trancher.
- Si la PR concerne un livrable externe, relire et valider le contenu avant de le partager.
