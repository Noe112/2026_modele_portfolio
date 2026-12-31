# README

# Accessibilité aux transports publics dans le district de Lugano

## 1. Description du projet

Ce projet analyse la relation entre la densité de population et la qualité de la desserte en transports publics dans le district de Lugano (Luganese), dans le canton du Tessin.

L’objectif est de déterminer si les zones les plus densément peuplées bénéficient d’une meilleure desserte en transports publics que les zones périphériques.

L’analyse comprend le prétraitement des géodonnées dans QGIS, une analyse exploratoire et une modélisation spatiale réalisée en Python à l’aide d’un arbre de décision (*Decision Tree Classifier*).

## 2. Sources des données

Trois sources principales de données ont été utilisées :

| Données | Fournisseur | Utilisation |
|---|---|---|
| swissBOUNDARIES3D | swisstopo | Délimitation du district de Lugano |
| STATPOP | Office fédéral de la statistique (OFS) | Calcul de la densité de population |
| Classes de qualité des transports publics | Office fédéral du développement territorial (ARE) | Identification des classes d’accessibilité (A, B, C, D) |

## 3. Structure du projet

- `01_Donnees_brutes/` : données originales téléchargées.
- `02_Donnees_traitees/` : données géographiques après prétraitement.
- `03_Projet_QGIS/` : projet QGIS et modèle de prétraitement.
- `04_Exports/` : résultats exportés de l’analyse.
- `mon_projet.ipynb` : notebook Python contenant l’analyse exploratoire, la modélisation et les résultats.
- `rapport_final.md` : rapport final du projet
- `README_projet.ipynb` : README
  
## 4. Instructions d’exécution

### Prérequis

- QGIS 4.2 ou version compatible.
- Python 3.
- Jupyter Notebook ou JupyterLab.
- Les bibliothèques Python suivantes : `geopandas`, `pandas`, `numpy`, `matplotlib` et `scikit-learn`.

### Exécution

1. Télécharger ou cloner le dépôt GitHub.
2. Conserver la structure des dossiers du projet.
3. Installer les bibliothèques Python nécessaires.
4. Ouvrir `mon_projet.ipynb` dans Jupyter Notebook ou VS Code.
5. Exécuter les cellules du notebook dans l’ordre, de haut en bas.
