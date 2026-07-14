---
name: neospace-autopilot
description: Pilote une mission Codex avec GPT-5.6 Luna, Terra ou Sol en notant son ambiguïté, son risque, sa durée et la difficulté de vérification. Utiliser lorsque l’utilisateur invoque explicitement /neospace-autopilot, veut préserver son quota, hésite entre les modèles GPT-5.6 ou demande une exécution longue avec escalade automatique.
---

# Neospace Autopilot

Choisir le modèle le moins coûteux capable de réussir la mission, puis augmenter la puissance uniquement lorsque des preuves le justifient. Garder les tâches, décisions et validations visibles dans Codex.

## 1. Préparer la fiche de mission

Écrire avant toute exécution :

```markdown
Résultat attendu :
Périmètre autorisé :
Actions interdites ou soumises à validation :
Preuve de réussite :
Mode : Éco | Équilibré | Maximum
```

Ne jamais déduire une autorisation de déploiement, de suppression, d’achat, de publication ou d’envoi externe.

Utiliser **Équilibré** si l’utilisateur ne précise aucun mode.

## 2. Calculer l’indice de mission

Attribuer de 0 à 2 points sur quatre axes :

| Axe | 0 | 1 | 2 |
| --- | --- | --- | --- |
| Ambiguïté | Procédure évidente | Choix locaux | Architecture ou objectif à découvrir |
| Impact | Local et réversible | Plusieurs surfaces | Production, sécurité ou données sensibles |
| Endurance | Action courte | Plusieurs étapes | Travail long ou plusieurs phases |
| Vérification | Test mécanique | Revue nécessaire | Pas d’oracle simple ou preuves contradictoires |

Additionner les quatre scores :

- **0–2 : Luna**
- **3–5 : Terra**
- **6–8 : Sol**

Appliquer ensuite le mode :

- **Éco** : préférer le niveau inférieur lorsque l’impact est inférieur à 2 et qu’une validation objective existe.
- **Équilibré** : suivre directement l’indice.
- **Maximum** : ajouter un contrôle Sol lorsque l’impact ou la vérification vaut 2. Ne pas utiliser Ultra automatiquement.

Expliquer le score en une phrase. Ne jamais présenter l’indice comme une mesure scientifique : c’est une règle de routage pratique.

## 3. Choisir l’effort

| Effort | Utilisation |
| --- | --- |
| `low` | Modification mécanique, recherche rapide, test ciblé |
| `medium` | Tâche bornée avec quelques décisions |
| `high` | Implémentation multi-fichiers, débogage ou revue substantielle |
| `xhigh` | Architecture, diagnostic difficile ou fort coût d’erreur |
| `ultra` | Mission longue autorisée, périmètres isolés et délégation imbriquée volontaire |

Luna ne prend pas `ultra`. Ne jamais réduire silencieusement un effort demandé par l’utilisateur.

## 4. Choisir une exécution

### Vol direct

Utiliser un seul modèle lorsque la mission possède un résultat et une validation uniques.

- Luna exécute les tâches mécaniques et vérifiables.
- Terra construit les fonctionnalités et corrige les problèmes bornés.
- Sol résout les décisions ambiguës ou à fort impact.

### Vol avec escales

Créer plusieurs tâches Codex visibles uniquement lorsque les phases produisent des artefacts distincts.

Exemples de séquences :

- Sol décide → Terra construit → Luna vérifie.
- Luna collecte les faits → Sol diagnostique → Terra corrige.
- Terra construit → Sol contrôle une décision risquée.

Ne pas forcer une séquence fixe. Une tâche enfant doit réduire une incertitude ou produire un artefact indispensable.

Utiliser les outils de tâches de l’application Codex, avec les identifiants :

| Modèle | Identifiant |
| --- | --- |
| Luna | `gpt-5.6-luna` |
| Terra | `gpt-5.6-terra` |
| Sol | `gpt-5.6-sol` |

Créer chaque tâche avec un modèle, un effort, un résultat, des entrées, des limites et une preuve attendue. Ne jamais remplacer ces tâches visibles par des processus cachés.

## 5. Tenir le journal de vol

Maintenir ce tableau pendant la mission :

```markdown
| Étape | Modèle | Effort | Artefact | Preuve | Statut |
| --- | --- | --- | --- | --- | --- |
| ... | ... | ... | ... | ... | ... |
```

Une seule tâche peut écrire dans le même checkout à la fois. Utiliser des worktrees uniquement pour des périmètres réellement indépendants.

Ne pas lancer une étape avant que son entrée existe. Transmettre l’artefact réel — fichier, diff, test, commit ou capture — et non un simple résumé.

## 6. Gérer les turbulences

- Réessayer au même niveau uniquement après une erreur transitoire ou un brief incomplet.
- Faire passer Luna à Terra après un échec non évident ou une décision à plusieurs branches.
- Faire passer Terra à Sol lorsque l’architecture devient incertaine, que les preuves se contredisent ou que le coût d’une erreur augmente.
- Redescendre après la décision : Sol peut cadrer, puis Terra ou Luna exécuter.
- Arrêter si l’escalade requise est indisponible ou dépasse une limite de quota fixée par l’utilisateur.
- Ne jamais déclarer une réussite sans la preuve prévue dans la fiche de mission.

## 7. Terminer la mission

Commencer le rapport par le résultat. Ajouter ensuite :

- le mode et l’indice calculé ;
- les modèles et efforts réellement utilisés ;
- les artefacts produits ;
- les validations réussies ;
- les escalades et leur raison ;
- le quota ou les tokens seulement s’ils sont exposés par Codex ;
- les limites ou risques restants.

Ne jamais confondre le plan initial avec le trajet réellement parcouru.
