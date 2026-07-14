# Neospace Autopilot

Le skill Codex qui choisit automatiquement entre GPT-5.6 Luna, Terra et Sol sans brûler inutilement votre quota.

Autopilot évalue chaque mission sur quatre axes : ambiguïté, impact, endurance et difficulté de vérification. Il sélectionne ensuite le modèle et le niveau de raisonnement adaptés, puis augmente la puissance uniquement lorsqu’un résultat ou un échec le justifie.

## Modes

- **Éco** : priorité au quota, avec Luna et Terra dès qu’une validation objective existe.
- **Équilibré** : meilleur compromis entre capacité, vitesse et consommation.
- **Maximum** : contrôle renforcé par Sol pour les décisions sensibles.

## Installation

Copiez le dossier suivant dans votre projet :

```text
.agents/skills/neospace-autopilot/
```

Puis utilisez le skill dans Codex :

```text
Utilise /neospace-autopilot en mode Éco pour cette tâche : <votre mission>
```

Ou laissez Autopilot choisir le mode :

```text
Utilise /neospace-autopilot pour cette tâche : <votre mission>
```

## Principe de routage

```text
Mission courte et vérifiable      → Luna
Fonctionnalité ou correction      → Terra
Architecture ou décision risquée  → Sol
```

Pour une mission complexe, Autopilot peut créer plusieurs tâches Codex visibles et leur transmettre des artefacts vérifiables : plan, fichiers, diff, tests ou commit.

## Exemple

```text
Utilise /neospace-autopilot en mode Équilibré pour ajouter une authentification à cette application, écrire les tests et vérifier la migration sans déployer.
```

Autopilot produit une fiche de mission, calcule son indice, choisit les modèles, conserve un journal de vol et termine avec les preuves obtenues.
