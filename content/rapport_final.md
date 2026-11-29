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

## Cartes des résultats

### Carte des prédictions

Cette carte présente les valeurs du rapport ET/ETp prédites par le modèle de régression linéaire.

![Carte des prédictions du rapport ET/ETp](carte_predictions.webp)

### Carte des résidus

Cette carte représente les différences entre les valeurs observées et les valeurs prédites sur le jeu de test.

![Carte des résidus du modèle](carte_residus.webp)
