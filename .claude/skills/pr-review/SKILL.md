---
name: pr-review
description: Effectue une revue de pull request structurée (correction, sécurité, tests, lisibilité) avec des commentaires clairs et actionnables. À utiliser quand l'utilisateur demande de relire, reviewer ou commenter une PR ou un diff.
# allowed-tools (optionnel) : outils utilisables SANS demander d'autorisation
# quand le skill est actif. Les autres outils restent possibles, mais avec
# confirmation à chaque fois. Ici : lecture seule (une revue observe, ne modifie pas).
#   Read              : lire les fichiers modifiés en entier (contexte autour du diff)
#   Grep              : chercher où une fonction ou variable est utilisée (impact)
#   Glob              : retrouver des fichiers par motif (ex. tests associés)
#   Bash(git diff:*)  : voir les changements de la PR
#   Bash(git log:*)   : lire l'historique et les messages de commit
#   Bash(git show:*)  : inspecter un commit précis
#   Bash(gh pr view:*): lire titre, description et commentaires de la PR
#   Bash(gh pr diff:*): récupérer le diff d'une PR GitHub
# Syntaxe Bash(cmd:*) : autorise uniquement cette commande avec n'importe quels
# arguments (git push, rm, etc. ne sont pas couverts).
allowed-tools: Read, Grep, Glob, Bash(git diff:*), Bash(git log:*), Bash(git show:*), Bash(gh pr view:*), Bash(gh pr diff:*)
# model (optionnel) : modèle utilisé pour exécuter le skill, quel que soit
# celui de la session. Omettre le champ pour utiliser le modèle par défaut.
model: sonnet
---

# Revue de pull request : bonnes pratiques

## Procédure

1. **Comprendre le contexte** : lire le titre, la description et le ticket lié. Si l'objectif n'est pas clair, le signaler en premier.
2. **Vue d'ensemble** : taille de la PR, fichiers touchés, cohérence avec l'objectif annoncé.
3. **Revue détaillée** : parcourir le diff avec la checklist ci-dessous.
4. **Synthèse** : donner un verdict et la liste priorisée des remarques.

## Checklist

- **Correction** : la logique fait-elle ce qui est annoncé ? Cas limites, valeurs nulles, erreurs, concurrence.
- **Sécurité** : validation des entrées, injection, gestion des droits, secrets ou données personnelles dans le code ou les logs.
- **Tests** : le nouveau comportement et les cas d'erreur sont-ils couverts ? Les tests sont-ils fiables ?
- **Lisibilité** : noms explicites, fonctions courtes, pas de duplication, commentaires utiles (le *pourquoi*).
- **Conception** : cohérence avec l'architecture existante, pas de sur-ingénierie.
- **Performance** : requêtes ou boucles coûteuses, appels réseau inutiles.
- **Compatibilité** : changements d'API, migrations, rétrocompatibilité.
- **Documentation** : README, changelog, commentaires d'API à jour.
- **Périmètre** : la PR ne mélange pas plusieurs sujets sans rapport.

## Niveaux de sévérité

| Préfixe | Signification |
|---------|---------------|
| 🔴 **Bloquant** | Bug, faille de sécurité ou régression : à corriger avant la fusion |
| 🟠 **Important** | Problème de conception ou de maintenabilité à traiter |
| 🟡 **Suggestion** | Amélioration souhaitable, non bloquante |
| 🔵 **Question** | Demande de clarification |
| 🟢 **Éloge** | Point positif à souligner |

## Rédiger les commentaires

1. Commenter le **code**, pas la personne.
2. Expliquer le **pourquoi** et proposer une solution.
3. Poser des questions plutôt que d'imposer quand l'intention est incertaine.
4. Signaler aussi ce qui est bien fait.

### Exemples

**Bon :**

```
🔴 Bloquant (api/users.py:42) : `user` peut être None si l'ID n'existe
pas, ce qui lève une AttributeError et renvoie un 500.
Suggestion : renvoyer un 404 si `get_user()` retourne None.
```

```
🟡 Suggestion : cette boucle exécute une requête par commande (N+1).
Un `select_related("customer")` réduirait cela à une seule requête.
```

```
🔵 Question : y a-t-il une raison de ne pas réutiliser `format_date()`
du module utils ?
```

**À éviter :**

| Commentaire | Problème |
|-------------|----------|
| « Ce code est nul. » | Personnel, aucune piste d'amélioration |
| « À changer. » | Vague, sans raison |
| « Pourquoi tu as fait ça ? » | Ton accusateur, sans contexte |
| « LGTM » sans lecture | Revue non effectuée |

## Format de la synthèse

```
## Résumé
<1 à 2 phrases : ce que fait la PR et l'impression générale>

## Verdict
✅ Approuvée | 💬 Approuvée avec remarques | ❌ Modifications demandées

## Remarques
- 🔴 ...
- 🟠 ...
- 🟡 ...

## Points positifs
- ...
```

## Rappels

- Ne jamais reproduire de secrets ou de données client trouvés dans le diff : les signaler sans les citer.
- Rester factuel : distinguer ce qui est un fait vérifié dans le code d'une opinion ou d'une préférence.
- Pour les risques juridiques ou de conformité (RGPD, par exemple), orienter vers les équipes compétentes (Legal, Compliance, DPO).
