# projet_signalement_conso

Lien vers le dashboard : https://datastudio.google.com/s/t2pXAaGFw4Y

# YAKOI – Analyse des rappels produits et prévention des risques sanitaires

**Python | Pandas | NumPy | SQL | Google BigQuery | Data Cleaning | Data Visualization | Business Intelligence**

## Contexte du projet

Face à la multiplication des alertes sanitaires et des rappels de produits alimentaires et non alimentaires, l'accès à une information claire et exploitable constitue un enjeu majeur pour la sécurité des consommateurs.

YAKOI est un projet collaboratif de Data Analytics visant à analyser les rappels de produits en France et au sein de l'Union européenne, à identifier les principales sources de risques et à évaluer la réactivité des acteurs économiques.

L'ambition du projet est de passer d'une logique réactive de gestion des rappels à une démarche de prévention, en s'appuyant sur l'analyse des données publiques.

## Objectifs du projet

- Analyser l'évolution des alertes et des rappels de produits.
- Identifier les catégories de produits les plus concernées et les principaux risques sanitaires.
- Étudier l'origine géographique des produits faisant l'objet d'alertes.
- Évaluer les mesures correctives prises par les professionnels et les autorités publiques.
- Analyser la contribution des consommateurs au système d'alerte français et la réactivité des entreprises.
- Contribuer à une démarche globale d'évaluation des risques produits à destination des consommateurs.

## Sources de données

Le projet repose sur quatre bases de données officielles françaises et européennes, représentant plus de 1,8 million d'enregistrements dans les sources initiales.

| Source | Description | Volume initial |
|---|---|---:|
| RappelConso | Rappels de produits en France | 18 399 |
| SignalConso | Signalements des consommateurs | 1 733 022 |
| Safety Gate | Alertes européennes non alimentaires | 32 332 |
| RASFF | Alertes européennes alimentaires | 32 132 |

La période principale d'analyse descriptive couvre les années 2021 à 2025.

## Ma contribution au projet

Dans le cadre de ce projet collectif, j'ai pris en charge deux volets d'analyse : l'analyse descriptive des alertes produits au sein de l'Union européenne et l'analyse du marché français, avec un focus sur les signalements consommateurs et la réactivité des professionnels.

### 1. Analyse descriptive des alertes produits au sein de l'Union européenne

- **État des lieux des alertes européennes :** analyse des volumes, des tendances temporelles et des principaux pays déclarants.
- **Analyse géographique :** étude des pays d'origine des produits concernés, distinction entre pays membres et hors Union européenne, comparaison des volumes d'alertes et de leur gravité moyenne.
- **Analyse des rappels non alimentaires :** identification des catégories de produits les plus concernées et répartition des types de risques.
- **Analyse des mesures correctives :** étude des mesures prises par les opérateurs économiques et les autorités publiques, des acteurs concernés et de leur évolution temporelle.
- **Analyse des rappels alimentaires :** identification des principales catégories de produits concernées, des risques associés et analyse des indicateurs de gravité.

### 2. Analyse du marché français

- **Contribution des consommateurs au système d'alerte :** analyse de l'évolution des signalements et des taux de transmission, de lecture et de réponse.
- **Analyse des comportements de signalement :** identification des types d'activité et des catégories d'entreprises les plus signalés.
- **Évaluation de la réactivité des professionnels :** analyse des différentes étapes du traitement des signalements, des statuts de réponse et des promesses d'action.

## Méthodologie et réalisations techniques

### Extraction et exploration des données

- Extraction des données depuis Google BigQuery à l'aide de requêtes SQL.
- Connexion entre Python et BigQuery via la bibliothèque Pandas GBQ.
- Analyse exploratoire des jeux de données (EDA).
- Identification des valeurs manquantes, des incohérences et des périodes incomplètes.
- Analyse des distributions et de la qualité des données.

### Nettoyage et transformation de la base SignalConso

Traitement d'un jeu de données de 1 733 022 enregistrements :

- Harmonisation de 43 catégories initiales en 23 catégories métier à l'aide d'un dictionnaire de correspondance.
- Standardisation des statuts de traitement des signalements.
- Conversion des types de données et normalisation des dates.
- Sélection des variables pertinentes pour l'analyse.
- Identification des anomalies et des données géographiques manquantes.
- Segmentation des signalements traités par SignalConso et de ceux redirigés vers RéponseConso.
- Analyse des proportions et des statuts de réponse.
- Chargement des données nettoyées dans Google BigQuery.

### Transformation des données non structurées de Safety Gate

Construction d'une table analytique dédiée aux mesures correctives concernant les produits non alimentaires :

- Développement de fonctions Python personnalisées pour extraire les informations contenues dans des champs textuels complexes.
- Utilisation d'expressions régulières (Regex) pour segmenter les mesures.
- Transformation des données multivaluées à l'aide de la méthode `explode()` de Pandas.
- Conservation d'un identifiant source pour assurer la traçabilité des enregistrements.
- Identification de l'initiateur de la mesure : autorités publiques ou opérateurs économiques.
- Extraction de l'acteur concerné : fabricant, importateur, distributeur, détaillant, etc.
- Harmonisation des mesures correctives en 10 catégories.
- Déduplication multicritère pour limiter les doubles comptages.

Cette transformation a permis de passer de 7 542 lignes sources à une table analytique de 9 487 mesures dédupliquées.

### Analyse et construction des indicateurs

- Définition et suivi d'indicateurs clés de performance (KPI).
- Analyse des volumes, proportions et taux de traitement.
- Comparaison des évolutions annuelles, trimestrielles et mensuelles.
- Segmentation des données par catégorie, origine géographique, niveau de gravité et type de risque.
- Analyse du parcours de traitement des signalements : transmission, lecture, réponse et promesse d'action.
- Conception de visualisations et restitution des résultats sous forme de dashboard Looker Studio

## Principaux résultats

- 27 571 alertes européennes recensées dans le périmètre d'analyse entre 2021 et 2025.
- 497 375 signalements consommateurs recensés en France en 2025, soit une hausse de 56,4 % par rapport à 2024.
- 77,5 % des signalements transmis aux professionnels ont été lus en 2025.
- 91,1 % des signalements lus ont obtenu une réponse.
- 112 088 promesses d'action enregistrées en 2025.
- Les rappels de produits, les retraits du marché et les suppressions de référencement constituent les principales mesures correctives recensées dans la table analysée.

Ces résultats mettent en évidence l'importance de la vigilance des consommateurs, de la traçabilité des produits et de la transformation des signalements en actions correctives concrètes.

## Compétences mobilisées

- Data Cleaning & Data Wrangling
- Analyse exploratoire des données (EDA)
- Manipulation de données volumineuses
- Extraction et structuration de données textuelles
- Feature Engineering
- Contrôle de la qualité des données
- Processus ETL
- Analyse descriptive et comparative
- Analyse de séries temporelles
- Construction et suivi de KPI
- Data Visualization & Business Intelligence
- Data Storytelling
- Analyse métier et aide à la décision
- Travail collaboratif

## Technologies utilisées

- **Python** : traitement, transformation et analyse des données.
- **Pandas / NumPy** : manipulation et préparation des données.
- **Regex** : extraction et structuration de données textuelles.
- **SQL** : interrogation et extraction des données.
- **Google BigQuery** : stockage et centralisation des données.
- **Jupyter Notebook** : développement et documentation des traitements.
- **Looker Studio** : visualisation et restitution des résultats.

## Livrables

- Notebook Python : nettoyage et analyse de la base SignalConso.
- Notebook Python : transformation des mesures correctives européennes non alimentaires.
- Dashboard final d'analyse comparative France / Union européenne.
- Présentation du projet et de ses enjeux métier.

## Perspectives

Le projet collectif aboutit à la proposition d'un score de risque YAKOI reposant sur la gravité des rappels, leur fréquence et le niveau de transformation des produits alimentaires.

À terme, cette démarche pourrait contribuer au développement d'un outil d'aide à la décision permettant aux consommateurs de mieux évaluer les risques associés à leurs achats et de recevoir des alertes personnalisées.
