# Rapport final

Lien vers l'archive zip du projet: [OneDrive](https://unils-my.sharepoint.com/:u:/g/personal/basile_meichtry_unil_ch/IQBM9SxPKvvLT5dtvHXUfZVRAY_IBEHTt0bLdTatDgMi8co?e=wbMHaf)

## Peut-on prédire le stress hydrique des surfaces forestières du Valais central en 2018 à partir du relief et des caractéristiques de l’urbanisation environnante, sans utiliser de données climatiques ?

## 1. Contexte et objectifs

Le stress hydrique des forêts est un enjeu croissant en Valais central, une région intra-alpine parmi les plus sèches de Suisse, où les étés chauds comme celui de 2018 mettent la végétation sous contrainte. L'indice ET/ETp, rapport entre l'évapotranspiration réelle et l'évapotranspiration potentielle, fournit une estimation de cette contrainte : plus il est faible, plus la disponibilité en eau limite la forêt. 

Plusieurs facteurs pourraient influencer la répartition spatiale de cet indice. L’urbanisation, notamment par l’imperméabilisation des sols et l’effet d’îlot de chaleur urbain, pourrait modifier la disponibilité en eau pour les forêts. Le relief, à travers l’altitude et la pente, peut également influencer les conditions locales d’exposition et de disponibilité en eau et sera pris en compte dans l’analyse. <br>
Ce travail cherche donc à savoir s'il est possible de prédire le stress hydrique des surfaces forestières du Valais central en 2018 à partir des caractéristiques du relief et de l'urbanisation environnante, sans intégrer directement de données climatiques. Deux modèles de régression linéaire sont comparés : un premier modèle utilisant uniquement l'altitude et la pente, et un second intégrant également la densité urbaine et la distance aux zones urbanisées. Les performances des modèles sont évaluées sur un jeu de test constitué de blocs spatiaux distincts de ceux utilisés pour l'entraînement.
Trois hypothèses sont testées :

1. les caractéristiques topographiques (altitude, pente) expliquent une part importante de la variabilité spatiale de l'ET/ETp
2. l'ajout de l'urbanisation (densité urbaine, distance aux zones urbanisées) améliore les performances du modèle 
3. une part de la variabilité reste inexpliquée, ce qui indique l'influence de facteurs locaux absents du modèle.

La démarche suit un plan d'étude en quatre temps : construction d'un tableau d'analyse à partir des données sources, ajustement des deux modèles comparés à un benchmark, analyse des résidus, puis cartographie des prédictions. Les cartes et graphiques présentés comprennent la carte des prédictions du rapport ET/ETp par le modèle, la carte des résidus calculés sur le jeu de test ainsi qu'un graphique comparant les valeurs observées et prédites, accompagné des intervalles de prédiction.

## 2. Méthodologie
### 2.1 Géodonnées
Les données utilisées proviennent principalement de l'Office fédéral de l'environnement (OFEV/FOEN) et de l'Office fédéral de topographie (swisstopo). Elles comprennent six jeux de données couvrant le Valais central, dans le système de coordonnées CH1903+ / LV95 (EPSG:2056). Les altitudes, lorsqu'elles existent, sont référencées au système altimétrique LN02 (EPSG:5728).

Le rapport ET/ETp de 2018, fourni par le FOEN sous forme de raster de résolution 250 × 250 m, constitue la variable à expliquer. Le modèle numérique de terrain swissALTIRegio, fourni par swisstopo avec une résolution de 10 × 10 m, sert au calcul de l'altitude et de la pente moyennes pour chaque cellule d'analyse.

Les données vectorielles swissTLM3D de 2021 présentent des précisions géométriques dépendant du type d'objet. Elles comprennent le réseau routier, les empreintes des bâtiments et la couverture du sol. Les routes et les bâtiments sont utilisés pour construire les variables décrivant l'urbanisation, tandis que la couverture du sol permet d'identifier les surfaces forestières. Enfin, les limites administratives issues de swissBOUNDARIES3D servent à délimiter la zone d'étude.

| Données utilisées | Nom de la couche originale | Fournisseur | Type | Lien de téléchargement | Date de téléchargement | Système de coordonnées | Résolution / échelle | Rôle dans l'analyse |\
|---|---|---|---|---|---|---|---|---|\
|Indice ET/ETp 2018|wald-wasserverfuegbarkeit_pflanzen_2018|Federal Office for the Environment FOEN|Raster|[data.geo.admin]\(https\://data.geo.admin.ch/ch.bafu.wald-wasserverfuegbarkeit_pflanzen/wald-wasserverfuegbarkeit_pflanzen_2018/wald-wasserverfuegbarkeit_pflanzen_2018_2056.tif)|27.10.2026|EPSG:2056 - CH1903+ / LV95|250x250| variable à expliquer\
|Modèle Numérique de Terrain| swissALTIRegio| swisstopo| Raster|[swisstopo]\( https\://www\.swisstopo.admin.ch/fr/modele-altimetrique-swissaltiregio) |01.11.2026|EPSG:2056 - CH1903+ / LV95| 10x10m| variable d’entrée pour le calcul de l’altitude et de la pente\
|Routes 2021| swissTLM3D_2021 (TLM_STRASSE)|swisstopo| vecteur (lignes)| [swisstopo]\(https\://www\.swisstopo.admin.ch/de/landschaftsmodell-swisstlm3d)| 27.10.2026|LV95 LN02| 0.2-1.5m| variable d’entrée pour calcul de distance et de densité|\
|Bâtiments 2021| swissTLM3D_2021 (TLM_GEBAEUDE_FOOTPRINT)|swisstopo| vecteur (polygones)|[swisstopo]\(https\://www\.swisstopo.admin.ch/de/landschaftsmodell-swisstlm3d) |27.10.2026| LV95 LN02| 0.2-1.5m| variable d’entrée pour calcul de distance et de densité|\
|Couverture du sol 2021| swissTLM3D_2021 (TLM_BODENBEDECKUNG)|swisstopo|vecteur (polygones)|[swisstopo]\(https\://www\.swisstopo.admin.ch/de/landschaftsmodell-swisstlm3d)| 27.10.2026| LV95 LN02| 1-3m|variable d’entrée et délimitation des surfaces forestières|\
|Limites des districts |swissBOUNDARIES3D (TLM_BEZIRKSGEBIET)|swisstopo| vecteur (polygones)|[swisstopo]\( https\://www\.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d)| 27.10.2026|LV95 LN02| ± 0,5 m|Délimitation de la zone d’étude|


## Cartes des résultats

### Carte des prédictions

Cette carte présente les valeurs du rapport ET/ETp prédites par le modèle de régression linéaire.

![Carte des prédictions du rapport ET/ETp](carte_predictions.webp)

### Carte des résidus

Cette carte représente les différences entre les valeurs observées et les valeurs prédites sur le jeu de test.

![Carte des résidus du modèle](carte_residus.webp)
