# Contribuer à NEXUS / GRAPH

Merci de votre intérêt pour NEXUS / GRAPH. Les contributions sont les bienvenues : corrections de bugs, améliorations reproductibles, nouveaux notebooks, visualisations, optimisations CUDA, documentation ou interfaces.

## Avant de commencer

1. Vérifiez les issues existantes. Sur GitHub, choisissez le formulaire [bug](.github/ISSUE_TEMPLATE/bug_report.yml) ou [fonctionnalité](.github/ISSUE_TEMPLATE/feature_request.yml) approprié.
2. Gardez les changements ciblés et documentés.
3. Ne modifiez pas les identifiants préfixés `lastfm:*` et `movielens:*`.
4. Ne fusionnez jamais les deux populations, même si certains identifiants numériques se chevauchent.
5. N’ajoutez pas de données personnelles, de secrets ou d’artefacts volumineux générés localement.

## Installation locale

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter pandas numpy torch networkx plotly ipywidgets scikit-learn gradio
```

Placez le dossier `Katia_dataset/` ou son archive ZIP dans un emplacement connu, puis mettez à jour les chemins de données dans les notebooks si nécessaire.

## Règles pour les données

- Utilisez la graine `42`.
- Conservez les splits fournis pour les comparaisons reproductibles.
- Utilisez `train.tsv` pour apprendre, `valid.tsv` pour sélectionner les paramètres et `test.tsv` une seule fois pour l’évaluation finale.
- Pour une évaluation temporelle MovieLens, utilisez exclusivement le split chronologique.
- Un négatif généré n’est pas une preuve de désintérêt : il s’agit d’une arête inconnue ou non observée.
- Validez que chaque tête, queue et relation existe dans les vocabulaires correspondants.

## Règles pour les modèles

- Conservez les dimensions, seeds et formats d’export compatibles avec l’interface lorsqu’une modification vise la branche principale.
- Documentez les hyperparamètres, les métriques et les versions des dépendances.
- Reportez au minimum MRR, Hits@1, Hits@3 et Hits@10 pour toute modification d’évaluation.
- N’utilisez pas les données de test pour sélectionner des hyperparamètres.
- Utilisez le même protocole d’évaluation pour TransE et ComplEx afin de produire une comparaison équitable.

## Validation avant pull request

Effectuez au minimum les vérifications suivantes :

```bash
# Vérifier les liens locaux et les fichiers du README
python - <<'PY'
from pathlib import Path
import re

root = Path(".")
text = (root / "README.md").read_text(encoding="utf-8")
missing = []
for target in re.findall(r"\]\(([^)#]+(?:#[^)]+)?\)", text):
    if "://" not in target and not (root / target).exists():
        missing.append(target)
if missing:
    raise SystemExit(f"Liens locaux manquants : {missing}")
print("README: liens locaux validés")
PY
```

Pour les changements de code ou de notebooks :

1. Exécutez le notebook concerné du début à la fin.
2. Vérifiez qu’aucune cellule ne dépend d’un chemin Windows, Kaggle ou personnel non documenté.
3. Vérifiez les fichiers TSV générés et `manifest.json`.
4. Vérifiez les exports `.npz` attendus.
5. Décrivez précisément les changements de résultats dans la pull request.

## Soumettre une pull request

Votre pull request doit inclure :

- une description concise du problème et de la solution ;
- les fichiers ou notebooks modifiés ;
- les commandes de validation exécutées ;
- les métriques avant/après lorsqu’elles existent ;
- les limites ou effets secondaires connus ;
- des captures d’écran pour toute modification de l’interface.

Le dépôt fournit un [modèle de pull request](.github/pull_request_template.md) pour aider à présenter ces informations. Sur GitHub, il apparaîtra automatiquement lors de la création d’une pull request.

Les contributions restent soumises à la [licence Apache 2.0](LICENSE).
