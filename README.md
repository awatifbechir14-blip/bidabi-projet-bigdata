# Clone → Adapt → Create : collecte OpenFoodFacts et classification d'images (cours BIDABI)

> Dépôt de travail du cours **Big Data and Business Intelligence** (Master BIDABI, Université Sorbonne Paris Nord), mené par **Awatif Bechir Youssouf** à partir du projet modèle de l'enseignant.

## Le code de départ (modèle du cours)

Le dépôt part du projet modèle fourni par l'enseignant, M. El-Nouty (dépôt « Clone → Adapt → Create »). Les scripts de `src/` en viennent et ne sont pas présentés ici comme une création personnelle :

| Fichier | Rôle |
|---|---|
| `src/data_loader.py` | Collecte de produits depuis l'API **OpenFoodFacts** (nouvelles tentatives automatiques, pagination, filtrage des produits valides, export CSV) |
| `src/asyscrapper.py` | Version **asynchrone** de la collecte (`asyncio`, `aiohttp`), requêtes et téléchargements d'images en parallèle |
| `src/classificator.py` | Classification d'images par **fine-tuning complet de ResNet-18** (poids ImageNet, MixUp, évaluation avec matrice de confusion, courbes ROC, t-SNE et UMAP) |

## Ma contribution

- ajout du fichier `requirements.txt` (dépendances du projet) ;
- constitution du jeu de données initial (`data/data.csv`).

La version la plus complète de mon travail sur ce sujet (environnement Python 3.12, plusieurs catégories de produits, versionnement DVC du dataset et du modèle) est dans le dépôt [`bidabi-clone-alone`](https://github.com/awatifbechir14-blip/bidabi-clone-alone).

## Lancer le code

```bash
pip install -r requirements.txt
python src/data_loader.py     # collecte synchrone OpenFoodFacts
python src/asyscrapper.py     # collecte asynchrone et images
python src/classificator.py   # entraînement et évaluation de ResNet-18
```

## Outils

`Python` · `PyTorch` · `torchvision` · `scikit-learn` · `matplotlib` · `seaborn` · `requests` · `aiohttp`
