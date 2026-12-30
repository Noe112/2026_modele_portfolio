[rapport_final.md](https://github.com/user-attachments/files/37006138/rapport_final.md)
# Rapport final

## 1.1 Contexte et objectifs
La qualité et la fréquence des transports publics constituent un élément important en matière de mobilité de la population, ainsi qu’un indicateur du développement d’une région ou d’un pays. Dans ce cas, l’analyse est réalisée à une échelle relativement locale, en se concentrant sur le district de Lugano : le Luganese.

L’objectif est d’identifier une relation entre la densité de population et la qualité des transports publics. Nous nous posons donc la question suivante : Existe-t-il une relation entre la densité de population et la qualité de la desserte en transports publics dans le district de Lugano ?

L’hypothèse formulée avant l’analyse des données était que les zones les plus densément peuplées tendent à bénéficier d’une meilleure qualité de service, tandis que celle-ci tend à diminuer dans les zones périphériques. Ce n’est qu’après l’analyse des géodonnées qu’il apparaît qu’il existe une relation positive entre les deux variables, mais que la densité de population ne suffit pas, à elle seule, à expliquer entièrement la qualité du service.

## Métodologie

### Géodonnées
| Élément | swissBOUNDARIES3D | STATPOP | Classes de qualité TP (ARE) |
|---|---|---|---|
| Couche | swissBOUNDARIES3D_1_5_LV95_LN02 — tlm_bezirksgebiet | statistik-bevoelkerung_haushalte_2025_ha_2056 | OeV_Gueteklassen_ARE |
| Fournisseur | Office fédéral de topographie (swisstopo) | Office fédéral de la statistique (OFS) | Office fédéral du développement territorial (ARE) |
| Type | Vecteur – polygones | Vecteur – polygones | Vecteur – polygones |
| Lien de téléchargement | https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d | https://statistik.admin.ch/en/asset/36856441?utm | https://data.geo.admin.ch/browser/index.html?utm#collections/ch.are.gueteklassen_oev |
| Date de téléchargement | 02.11.2026 | 02.11.2026 | 02.11.2026 |
| SCR | EPSG:2056 | EPSG:2056 | EPSG:2056 |
| Résolution / échelle | Référence généralisée à partir de GG25 au 1:25 000 | Grille de 100 × 100 m (1 ha) | Non applicable (données vectorielles) |
| Rôle dans l’analyse | Délimitation du district de Lugano et fond cartographique | Variable explicative (X) : calcul de la densité de population à partir de BBTOT | Variable à expliquer (Y) : classes de qualité du service (KLASSE : A, B, C, D) |
### Chaine de prétraitement
Délimitation de la zone d’étude : sélection du district de Lugano dans la couche « swissBOUNDARIES3D_1_5_LV95_LN02 — tlm_bezirksgebiet » à l’aide de l’attribut « name », permettant d’obtenir la couche limite_luganese.

Préparation des données de population : dans un premier temps, la couche « statistik-bevoelkerung_haushalte_2025_ha_2056 » doit être découpée afin de conserver uniquement les données concernant le Luganese. Pour cela, l’outil « Clip » est utilisé avec limite_luganese comme couche de superposition (Overlay layer), ce qui permet d’obtenir la couche population_luganese.
L’outil « Add Geometry Attributes » est ensuite utilisé pour calculer et ajouter à la couche population_luganese un champ contenant la superficie de chaque polygone (area), exprimée en m². Le résultat est la couche population_luganese_surface, qui contient les géométries originales enrichies avec l’information sur la superficie, nécessaire au calcul ultérieur de la densité de population.
Cette densité est calculée à l’aide de l’expression suivante, introduite dans la calculatrice de champs : "BBTOT" / "area" * 10000, où BBTOT correspond au nombre d’habitants par cellule (attribut de population_luganese_surface), area à la superficie de la cellule et 10 000 au nombre de mètres carrés contenus dans un hectare. On obtient ainsi le nouvel attribut de densité, exprimé en habitants par hectare (densite_ha).

Le même traitement « Clip » appliqué aux données de population est également effectué sur la couche « OeV_Gueteklassen_ARE », afin d’obtenir les données relatives à la qualité du service des transports publics que dans le Luganese.

Enfin, une jointure spatiale est effectuée afin d’associer à chaque cellule de population la classe d’accessibilité correspondante aux transports publics, créant ainsi la couche finale population_accessibilite_luganese.

## Résultats

### Régression spatialisée
Pour analyser la relation entre la densité de population et la qualité du service de transports publics, un modèle de classification basé sur un arbre de décision (Decision Tree Classifier) a été utilisé. Le modèle utilise la densité de population (densite_ha) comme variable explicative et les classes d’accessibilité de l’ARE (A, B, C, D) comme variable à prédire.
Le modèle a obtenu une précision (accuracy) de 47,2 % sur l’échantillon de test. La matrice de confusion montre des meilleures performances dans la classification de la classe D, tandis que les classes A, B et C sont plus difficiles à classer correctement. La carte des classes prédites montre une distribution spatiale dans laquelle les classes d’accessibilité les plus élevées tendent à se concentrer dans les zones urbaines, tandis que les classes inférieures sont davantage présentes dans les zones périphériques.

### Incertitudes
La confiance moyenne des classifications est de 42,5 %, tandis que l’incertitude moyenne, calculée comme le complément de la confiance, est de 57,5 %. Ces valeurs représentent le degré de confiance associé aux classifications du modèle et ne constituent pas des intervalles de confiance ou de prédiction formels. La carte de l’incertitude permet également d’observer comment la fiabilité des prédictions varie dans l’espace.
En ce qui concerne les incertitudes des données, la population est représentée à l’aide d’une grille statistique composée de cellules de 100 × 100 mètres, correspondant chacune à une superficie d’un hectare. La précision géométrique déclarée pour swissBOUNDARIES3D est d’environ + ou - 0,5 mètre. En revanche, aucune mesure quantitative spécifique de l’incertitude des classes ARE n’est disponible.
Dans l’ensemble, les résultats de l’analyse descriptive montrent une relation positive entre la densité de population et la qualité du service de transports publics. Toutefois, les performances limitées du modèle indiquent que la densité de population, à elle seule, ne suffit pas à expliquer toutes les différences en matière d’accessibilité. Le déséquilibre dans la distribution des classes et l’absence d’autres variables explicatives constituent des limites importantes de l’analyse.

## Données et métadonnées
Le dossier est accessible via le lien https://unils-my.sharepoint.com/:u:/r/personal/noe_decarlo_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fnoe%5Fdecarlo%5Funil%5Fch%2FDocuments%2FAccessibilite%5FLuganese%2Ezip&parent=%2Fpersonal%2Fnoe%5Fdecarlo%5Funil%5Fch%2FDocuments&share=cQphHQIOaS%5FYS7DB3IT8b3udEgUDcu8NtzEGG1phM3mSCNwpaA et contient lui-même 4 dossiers : dans `01_Donnees_brutes` se trouvent les données de la Confédération qui ont été téléchargées pour mener à bien le projet, `02_Donnees_traitees` contient quant à lui les géopackages temporaires issus du traitement des données sur QGIS ; dans `03_Projet_QGIS`, on trouve le projet QGIS, soit en format géopackage soit .qgz, ainsi que la chaîne de prétraitement effectuée en amont et celle du Modeler Designer. Enfin, les résultats de la modélisation se trouvent dans le dossier `04_export`. En dehors de ces dossiers se trouvent le notebook maître, le rapport final et le fichier README.
