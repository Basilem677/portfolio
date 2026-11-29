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

| Données utilisées | Nom de la couche originale | Fournisseur | Type | Lien de téléchargement | Date de téléchargement | Système de coordonnées | Résolution / échelle | Rôle dans l'analyse |
|---|---|---|---|---|---|---|---|---|
|Indice ET/ETp 2018|wald-wasserverfuegbarkeit_pflanzen_2018|Federal Office for the Environment FOEN|Raster|[data.geo.admin](https://data.geo.admin.ch/ch.bafu.wald-wasserverfuegbarkeit_pflanzen/wald-wasserverfuegbarkeit_pflanzen_2018/wald-wasserverfuegbarkeit_pflanzen_2018_2056.tif)|27.10.2026|EPSG:2056 - CH1903+ / LV95|250x250| variable à expliquer
|Modèle Numérique de Terrain| swissALTIRegio| swisstopo| Raster|[swisstopo]( https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissaltiregio) |01.11.2026|EPSG:2056 - CH1903+ / LV95| 10x10m, Précision: 1.5m| variable d’entrée pour le calcul de l’altitude et de la pente
|Routes 2021| swissTLM3D_2021 (TLM_STRASSE)|swisstopo| vecteur (lignes)| [swisstopo](https://www.swisstopo.admin.ch/de/landschaftsmodell-swisstlm3d)| 27.10.2026|LV95 LN02| 0.2-1.5m| variable d’entrée pour calcul de distance et de densité|
|Bâtiments 2021| swissTLM3D_2021 (TLM_GEBAEUDE_FOOTPRINT)| swisstopo| vecteur (polygones)|[swisstopo](https://www.swisstopo.admin.ch/de/landschaftsmodell-swisstlm3d) |27.10.2026| LV95 LN02| 0.2-1.5m| variable d’entrée pour calcul de distance et de densité|
|Couverture du sol 2021| swissTLM3D_2021 (TLM_BODENBEDECKUNG)|swisstopo|vecteur (polygones)|[swisstopo](https://www.swisstopo.admin.ch/de/landschaftsmodell-swisstlm3d)| 27.10.2026| LV95 LN02| 1-3m|variable d’entrée et délimitation des surfaces forestières|
|Limites des districts |swissBOUNDARIES3D (TLM_BEZIRKSGEBIET)|swisstopo| vecteur (polygones)|[swisstopo]( https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d)| 27.10.2026|LV95 LN02| ± 0,5 m|Délimitation de la zone d’étude|

### 2.1 Chaîne de pré-traitement

De nombreuses opérations sont nécessaires pour dériver le tableau d'analyse depuis les données sources. Celles-ci sont résumées ci-dessous avec la convention suivante: ovales bleus pour les données sources, rectangles jaunes pour les opérations de géotraitement, ovales verts pour les données transformées. Cette chaîne de géotraitements a entièrement été réalisée dans QGIS à l'aide du modeleur graphique. Le fichier correspondant `Stress_hydrique.model3` est fourni dans l'archive.

![Schéma de la chaîne de prétraitement](Chaine_traitements_Basile_Meichtry.webp)

*Figure 1 – Schéma de la chaîne de prétraitement des géodonnées.*

1. **Polygonisation du Raster ET/ETp** <br>
Le raster ET/ETp est polygonisé afin de transformer les cellules de la grille raster en entités vectorielles. Cette opération permet d'obtenir une représentation vectorielle de la grille de 250 × 250 m et d'utiliser les cellules comme unités spatiales pour les opérations de géotraitement ultérieures. La valeur ET/ETp est conservée comme attribut des entités.<br>
Cette étape est effectuée avec l'outil natif de QGIS "Pixels de raster en polygones", qui ne crée pas automatiquement d'indice unique pour chaque pixel. Ceci est résolu par l'étape supplémentaire "Ajouter un champ auto-incrémenté", qui ajoute le champ `id_pixel`.

2. **Sélection des surfaces forestières**<br>
L'opération "Extraire par expression" sur la couche `source_Couverture_du_sol`  permet de sélectionner les catégories correspondant aux surfaces forestières à partir de l'attribut `OBJEKTART`. Les codes 6, 12, 13 et 14 correspondent respectivement à la forêt buissonnante, la forêt, la forêt clairsemée et la surface boisée selon le Catalogue des objets swissTLM3D publié par swisstopo.


3. **Délimitation de la zone d'étude et découpage** <br>
Pour définir la zone d'étude au Valais Central, l'outil "Extraire par expression" a été utilisé sur la couche `source_limite_districts` , avec cette commande: `"NAME" IN ('Hérens', 'Sierre', 'Sion', 'Conthey')`.
Ensuite, les couches des bâtiments, des routes, des surfaces forestières, le MNT et la grille de 250x250 sont découpées à la zone d'étude à l'aide de l'outil "Couper".

4. **Calcul de la pente et statistiques zonales de l'altitude et de la pente**<br>
L'outil GDAL "Pente" permet de calculer la pente (`temp_raster_pente`) à partir du MNT initial, avec la même résolution (10x10m).<br><br>
La grille ET/ETp de 250x250m et les rasters de pente et d'altitude (MNT) n'ont donc pas la même résolution. L'outil "Statistiques de zone" permet d'agréger les informations de ces deux rasters à l'échelle de la grille de 250x250m en calculant leur moyenne pour chacun des pixel de cette grille.

5. **Sélection des pixels avec plus de 25 % de couverture forestière**<br>
Après avoir effectué l’intersection entre la grille de 250 × 250 m et les surfaces forestières, la calculatrice de champ permet de calculer la surface forestière présente dans chaque pixel. L’outil « Extraire par expression » est ensuite utilisé pour sélectionner uniquement les pixels dont la surface forestière est supérieure ou égale à 15 625 m² ("sum" >= 15625), ce qui correspond à au moins 25 % de la surface totale d’un pixel (62 500 m²). Ce seuil permet de retenir les pixels présentant une couverture forestière suffisamment importante pour être intégrés à l’analyse, sans exiger qu’ils soient entièrement recouverts de forêt.

6. **Buffers et création de la Zone urbaine**<br>
Afin de délimiter les zones urbanisées, des Buffer sont appliqués aux couches des routes et des bâtiments. Pour les routes, on suppose leur largeur à environ 12m, on applique donc un buffer de 6m. Pour les bâtiments, on applique deux buffers successifs, +75m puis -75m afin de regrouper les bâtiments proches en une zone continue.
Les couches sont ensuite fusionées avec l'outil "Union" puis "Dissoudre" pour obtenir une seule géometrie représentant la Zone urbaine.

7. **Calcul de la densité urbaine et de la distance aux zones urbanisées** <br>
La densité urbaine est calculée pour chaque pixel de la grille de 250x250 m à partir de la surface urbaine obtenue après intersection entre la zone urbaine et la grille. La calculatrice de champ permet de calculer le pourcentage de surface urbanisée dans chaque pixel à l'aide de l'expression `coalesce("surf_urb", 0) / 62500 * 100`, ou 62 500 correspond à la surface totale d'un pixel de 250x250m.<br>
La distance aux zones urbanisées est calculée à l'aide de l'outil "Joindre les attributs par le plus proche". Les centroïdes des pixels forestiers sont utilisé comme point de référence pour le calcul de cette distance.

Les buffers permettent de prendre en compte l'espace autour des routes et des bâtiments. Ils peuvent donc inclure des surfaces forestières ou naturelles dans la zone urbaine. La densité calculée représente ainsi la proportion du pixel incluse dans cette zone, et pas uniquement la surface réellement construite. Cela explique pourquoi certains pixels peuvent présenter à la fois une couverture forestière importante et une densité urbaine élevée.


## Cartes des résultats

### Carte des prédictions

Cette carte présente les valeurs du rapport ET/ETp prédites par le modèle de régression linéaire.

![Carte des prédictions du rapport ET/ETp](carte_predictions.webp)

### Carte des résidus

Cette carte représente les différences entre les valeurs observées et les valeurs prédites sur le jeu de test.

![Carte des résidus du modèle](carte_residus.webp)
