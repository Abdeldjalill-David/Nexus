# NEXUS / GRAPH

[![Licence Apache 2.0](https://img.shields.io/badge/licence-Apache%202.0-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-embeddings-EE4C2C.svg)](https://pytorch.org/)
[![Gradio](https://img.shields.io/badge/Gradio-interface-F97316.svg)](https://www.gradio.app/)
[![Kaggle](https://img.shields.io/badge/Kaggle-exécution%20directe-20BEFF.svg)](https://www.kaggle.com/code/torpidoff/nexus-interface?scriptVersionId=387000459)
[![Open Source](https://img.shields.io/badge/open%20source-oui-3DA639.svg)](LICENSE)
[![Made in Algeria](https://img.shields.io/badge/made_in-Algérie-006633.svg)](https://www.dz)
[![🇩🇿 Algeria](https://img.shields.io/badge/%F0%9F%87%A9%F0%9F%87%BF-Algérie-006633.svg)](https://www.dz)

[📄 Télécharger le rapport final (PDF)](Rapport_final/RapportRCRFinale.pdf)

**NEXUS / GRAPH** est une plateforme open source d'analyse de graphes de connaissances qui compare des modèles de plongements relationnels sur deux jeux de données HetRec 2011 : **Last.fm** et **MovieLens**.

Le projet reconstruit les données, entraîne **TransE** et **ComplEx**, exporte les embeddings, puis propose une interface interactive pour explorer les entités, les relations, les voisins et les prédictions du graphe.

<p align="center">
  <img src="assets/nexus-architecture.svg" alt="Architecture NEXUS / GRAPH" width="860">
</p>

## Points forts

- Deux graphes indépendants et préfixés, sans fusion de populations
- Prétraitement reproductible avec graine fixe (`seed=42`)
- Split 80/10/10 par utilisateur pour les interactions
- Double évaluation avec les modèles **TransE** et **ComplEx**
- Embeddings à 50 dimensions exportés au format `.npz`
- Interface Gradio pour l'exploration locale ou l'hébergement sur Hugging Face Spaces
- Support des GPU CUDA avec repli automatique sur CPU

## Indicateurs clés

| Jeu de données | Entités | Triplets d'entraînement | Interactions | Relations | Événements de tags |
|---|---:|---:|---:|---:|---:|
| **Last.fm** | 31 860 | 209 447 | 92 834 | 3 | 186 479 |
| **MovieLens** | 142 131 | 1 057 111 | 855 598 | 7 | 47 957 |

Les deux corpus sont préparés avec une séparation stricte entre les triplets statiques, les interactions et les événements de tags.

<p align="center">
  <img src="assets/nexus-kpi.svg" alt="Résultats comparatifs des modèles" width="860">
</p>

### Résultats de référence

Les valeurs suivantes proviennent des sorties capturées des notebooks de référence.

| Dataset | Modèle | MRR | Hits@1 | Hits@3 | Hits@10 |
|---|---|---:|---:|---:|---:|
| Last.fm | **TransE** | 0,0291 | 0,0078 | 0,0230 | 0,0629 |
| Last.fm | **ComplEx** | **0,0450** | **0,0157** | **0,0389** | **0,0963** |
| MovieLens | **TransE** | 0,0061 | 0,0014 | 0,0034 | 0,0086 |
| MovieLens | **ComplEx** | **0,0103** | **0,0016** | **0,0048** | **0,0172** |

Sur les quatre runs, **ComplEx obtient les meilleurs résultats**. Les scores faibles restent cohérents avec l'échelle des vocabulaires de graphes très volumineux et la difficulté de la recommandation filtrée.

> **Lecture responsable** : MRR et Hits@n mesurent le classement sur des candidats corrects connus. Ils ne constituent pas seuls une preuve de qualité commerciale. Utilisez une validation temporelle, un filtrage explicite des positifs connus et des mesures hors-ligne spécifiques à votre cas d’usage.

## Architecture

```mermaid
flowchart LR
    A[Archives HetRec 2011] --> B[Notebook de prétraitement]
    B --> C[TSV / manifest.json]
    C --> D[TransE]
    C --> E[ComplEx]
    D --> F[(Embeddings .npz)]
    E --> F
    F --> G[KGEBridge]
    G --> H[Interface Gradio]
```

Le pipeline comporte quatre étapes :

1. **Préparation** : normalisation des entités, relations, métadonnées et interactions.
2. **Apprentissage** : entraînement des embeddings avec PyTorch.
3. **Export** : génération de quatre artefacts `.npz`.
4. **Exploration** : chargement des modèles dans l’interface Gradio.

## Jeux de données

### Last.fm

- 1 892 utilisateurs
- 18 022 artistes
- 11 946 tags
- 92 834 interactions d'écoute
- Relations : `listened_to`, `friend_of`, `has_tag`

### MovieLens

- 2 113 utilisateurs
- 10 197 films
- 95 321 acteurs
- 13 222 tags
- 855 598 notations
- Relations : genres, réalisateurs, acteurs, pays, lieux, tags, notations

Les identifiants numériques se recouvrent entre les deux corpus, mais les populations sont indépendantes. Tous les identifiants préfixés (`lastfm:*` et `movielens:*`) doivent être traités comme des identités séparées.

## Structure du projet

```text
nexus/
├── README.md
├── LICENSE
├── data-preprocessing.ipynb
├── nexus-interface.ipynb
├── assets/
│   ├── nexus-architecture.svg
│   └── nexus-kpi.svg
└── ALgorithms/
    ├── TransE/
    │   ├── Trans_sur_Lastfm.ipynb
    │   └── TransE_sur_MovieLens.ipynb
    └── CompIEX/
        ├── complex_lastfm (1).ipynb
        └── complex_movielens.ipynb
```

## Installation

### Prérequis

- Python 3.10 ou supérieur
- JupyterLab ou Kaggle
- CUDA optionnel pour accélérer l'entraînement

### Créer l’environnement

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install jupyter pandas numpy torch networkx plotly ipywidgets scikit-learn gradio
```

### Obtenir les données

Placez `Katia_dataset.zip` ou le dossier extrait `Katia_dataset/` à côté du dépôt. Vous pouvez également définir un chemin absolu dans `data-preprocessing.ipynb`.

```text
Katia_dataset/
├── lastfm/
├── movielens/
└── original_archives/
```

## Utilisation rapide

### Exécution directe sur Kaggle

Un environnement Kaggle prêt à l’emploi est disponible :

- [**Notebook Nexus Interface**](https://www.kaggle.com/code/torpidoff/nexus-interface?scriptVersionId=387000459) — interface, entraînement et évaluation directement exécutables.
- [**Dataset Katia Dataset ZIP**](https://www.kaggle.com/datasets/torpidoff/katia-dataset-zip) — archive préparée avec les deux graphes indépendants, les splits et les artefacts de données nécessaires.

Cet environnement Kaggle est configuré pour permettre une exécution sans reconstruction locale préalable : les fichiers nécessaires sont déjà organisés, les chemins sont prêts à être résolus et les quatre expériences peuvent être lancées depuis le notebook. Ajoutez simplement le dataset Kaggle au notebook, activez éventuellement un GPU, puis exécutez toutes les cellules dans l’ordre.

### 1. Reconstituer les graphes préparés

Ouvrez puis exécutez toutes les cellules de :

```text
data-preprocessing.ipynb
```

Cela génère les fichiers TSV, les splitsets et `manifest.json` dans `Katia_dataset/`.

### 2. Entraîner les quatre modèles

Ouvrez les notebooks suivants :

- `ALgorithms/TransE/Trans_sur_Lastfm.ipynb`
- `ALgorithms/TransE/TransE_sur_MovieLens.ipynb`
- `ALgorithms/CompIEX/complex_lastfm (1).ipynb`
- `ALgorithms/CompIEX/complex_movielens.ipynb`

Configuration commune observée dans les notebooks :

| Paramètre | Valeur |
|---|---:|
| Dimension | 50 |
| Batch size | 1 024 |
| Optimiseur | Adam |
| Learning rate | 0,01 |
| Marge TransE | 0,25 |
| Régularisation ComplEx | `1e-3` |
| Graine | 42 |

Époques de référence :

| Dataset | TransE | ComplEx |
|---|---:|---:|
| Last.fm | 40 | 30 |
| MovieLens | 15 | 10 |

### 3. Exporter les artefacts

Le notebook d'interface produit l’ensemble des modèles attendu :

```text
models/
├── lastfm/
│   ├── transe.npz
│   └── complex.npz
└── movielens/
    ├── transe.npz
    └── complex.npz
```

### 4. Lancer l’interface

Ouvrez `nexus-interface.ipynb` et exécutez toutes les cellules. Le pont `KGEBridge` charge automatiquement les quatre exports, puis démarre Gradio.

L’interface permet notamment :

- de charger un graphe Last.fm ou MovieLens ;
- de changer de modèle ;
- de rechercher des entités par identifiant ou étiquette ;
- de visualiser les voisins ;
- de comparer les prédictions et les relations ;
- d'exporter des projections graphiques.

## Format des données

Tous les fichiers TSV utilisent l’encodage UTF-8 et une ligne d’en-tête.

| Fichier | Contenu |
|---|---|
| `entities.tsv` | vocabulaire, type, libellé et identifiant source |
| `relations.tsv` | relation, types tête/queue et description |
| `train.tsv` | triplets d'entraînement |
| `valid.tsv` | positifs de validation |
| `test.tsv` | positifs de test |
| `interactions.tsv` | ratings, comptes d’écoute et timestamps |
| `metadata_triples.tsv` | faits statiques du graphe |
| `tag_assignment_events.tsv` | événements horodatés de tags |
| `entity_attributes.tsv` | attributs des entités |
| `edge_attributes.tsv` | attributs des relations |

## Méthodologie

- Seed globale : `42`
- Deux jeux de données restent séparés
- Split aléatoire par utilisateur 80/10/10
- Les triplets statiques restent disponibles pendant l'entraînement
- Les négatifs sont générés par corruption de la tête ou de la queue
- Le recalage est effectué sur les entités du même type lorsque le notebook prévoit ce filtre
- Évaluation filtrée sur les positifs connus
- MovieLens propose un split alternatif chronologique sous `movielens/temporal/`

**Non fusionner les datasets** : l'identifiant numérique `55` peut désigner des entités totalement différentes dans Last.fm et MovieLens.

## Licence et réutilisation des données

Le code de ce dépôt est distribué sous licence **Apache 2.0**. Consultez [LICENSE](LICENSE).

Les données sources HetRec 2011 sont fournies pour un usage non commercial. Cette licence logicielle ne remplace pas les conditions d’utilisation des jeux de données. Vérifiez les notices présentes dans `lastfm/source_dataset_readme.txt` et `movielens/source_dataset_readme.txt` avant toute publication ou exploitation.

## Limites

- Les comptes d’écoute et les ratings sont des attributs secondaires ; TransE et ComplEx standard ne les utilisent pas comme pondération.
- La relation `rated` signifie qu’une note a été enregistrée, pas nécessairement que l’utilisateur aime le film.
- Les événements négatifs ne sont pas connus : une arête absente est une absence d’observation, pas forcément une absence de préférence.
- Les modèles doivent être recalibrés avec votre seuil de préférence, votre split temporel et votre politique de filtrage avant tout déploiement.

## Reproductibilité

1. Utilisez les fichiers de split préparés fournis.
2. Fixez la graine `42`.
3. Séparez les données avant toute adaptation de prétraitement.
4. Utilisez `valid.tsv` pour choisir l’époque ou les hyperparamètres.
5. Évaluez une seule fois sur `test.tsv`.
6. Conservez les métriques, versions de dépendances, paramètres et artefacts `.npz`.

## Contribuer

Les contributions sont bienvenues : bugs, notebooks reproductibles, tests, visualisations, optimisations CUDA, documentation ou nouvelles interfaces.

Consultez le [guide de contribution](CONTRIBUTING.md) pour les règles de travail, les validations attendues et la procédure de pull request.

Pour signaler un problème ou proposer une amélioration, utilisez les formulaires dédiés lorsque le dépôt est hébergé sur GitHub :

- [Signaler un bug](.github/ISSUE_TEMPLATE/bug_report.yml)
- [Proposer une fonctionnalité](.github/ISSUE_TEMPLATE/feature_request.yml)
- [Préparer une pull request](.github/pull_request_template.md)

GitHub affichera ces formulaires dans l’onglet **Issues** et le modèle dans **Pull requests**. Ils seront activés dès que ces fichiers seront publiés dans le dépôt GitHub.

Avant une pull request :

1. Gardez les datasets indépendants.
2. N’altérez pas les identifiants préfixés.
3. Ajoutez une validation minimale pour les structures TSV.
4. Ne commitez ni données personnelles ni artefacts volumineux générés localement.
5. Documentez les changements d’hyperparamètres et de métriques.

## Citation

Si vous utilisez les données ou les résultats de ce dépôt dans une publication ou un projet de recherche, conservez également les citations des sources HetRec 2011.

```text
Cantador, I., Brusilovsky, P., & Kuflik, T.
2nd Workshop on Information Heterogeneity and Fusion in Recommender Systems (HetRec 2011).
ACM Conference on Recommender Systems (RecSys 2011).
```

## Licence

Copyright 2026 les contributeurs de NEXUS / GRAPH.

Distribué sous licence Apache 2.0. Voir [LICENSE](LICENSE).
