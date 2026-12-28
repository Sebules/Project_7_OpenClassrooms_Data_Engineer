<a id="fr"></a>
# Concevoir et analyser une base de données NoSQL

[Français](#fr) | [English](#en)

Projet de conception et d’analyse d’une base MongoDB consacrée aux annonces de locations de courte durée à Paris et à Lyon, à leur analyse et à leur disponibilité pour une équipe d’analyse.

## Sommaire

- [Contexte et objectif](#contexte-et-objectif)
- [Données](#donnees)
- [Méthode](#methode)
- [Résultats](#resultats)
- [Architecture](#architecture)
- [Fichiers et outils](#fichiers-et-outils)
- [Exécution](#execution)

<a id="contexte-et-objectif"></a>
## Contexte et objectif

NosCités est une association qui collecte des données de plateformes de location afin d’éclairer le débat sur leur impact sur l’offre de logements. Le projet porte sur la restauration de données parisiennes après un incident, leur analyse, leur mise à disposition d’une équipe d’analyse et l’étude d’une architecture MongoDB résiliente et distribuée.

<a id="donnees"></a>
## Données

Les données regroupent des annonces de Paris et de Lyon, un dictionnaire de données et les quartiers parisiens. Les champs comprennent notamment le type de logement, le quartier, l’hôte, la disponibilité et les avis. Les documents sont semi-structurés et comportent des champs imbriqués ou variables, tels que les équipements. Les annonces parisiennes comprennent des dates de dernière collecte en juin 2024.

Le champ `property_city` distingue les annonces des deux villes, avec les valeurs `Paris` et `Lyon`.

<a id="methode"></a>
## Méthode

1. Charger les données parisiennes dans un DataFrame, consulter le dictionnaire de données, puis importer les documents dans MongoDB.
2. Interroger la collection avec des agrégations MongoDB et calculer des statistiques groupées avec Polars. Les requêtes portent sur les types de logement, les hôtes, les avis, les avis mensuels et les quartiers.
3. Connecter MongoDB à Power BI via Python et utiliser une mesure de moyenne des avis mensuels.
4. Ajouter les données lyonnaises, renseigner `property_city` et exporter la collection combinée au format JSON.
5. Configurer des ReplicaSets, un serveur de configuration et un cluster shardé avec `mongos` comme routeur. Utiliser `property_city` comme clé de partitionnement et associer des zones à Paris et Lyon.

<a id="resultats"></a>
## Résultats

| Mesure | Résultat |
|-|-|
| Annonces parisiennes | 95 885 |
| Annonces avec `has_availability: true` | 90 173 |
| Annonces lyonnaises | 9 973 |
| Annonces des deux villes | 105 858 |
| Annonces par type de logement | Logement entier : 85 733 ; chambre privée : 8 975 ; chambre d’hôtel : 776 ; chambre partagée : 401 |
| Cinq annonces avec le plus d’avis | 3 067 ; 2 620 ; 2 294 ; 2 105 ; 2 048 avis |
| Hôtes distincts | 71 979 |
| Réservation instantanée | 22 094 annonces, soit 23,04 % |
| Hôtes ayant plus de 100 annonces | 24, soit 0,03 % des hôtes |
| Super-hôtes distincts | 10 027, soit 13,93 % des hôtes |
| Moyenne de `reviews_per_month` par type de logement | Chambre partagée : 1,92 ; logement entier : 1,10 ; chambre privée : 1,30 ; chambre d’hôtel : 1,09 |
| Médiane du nombre d’avis, toutes annonces | 3,0 |
| Médiane du nombre d’avis par type de logement | Chambre privée : 3,0 ; chambre partagée : 4,0 ; logement entier : 3,0 ; chambre d’hôtel : 5,0 |
| Quartier parisien avec le plus d’annonces | Buttes-Montmartre : 10 555 |
| Annonces à Popincourt | 8 430 |
| Annonces à Vaugirard | 7 802 |
| Cinq quartiers avec la moyenne de `reviews_per_month` la plus élevée | Bourse : 1,58 ; Louvre : 1,38 ; Élysée : 1,32 ; Temple : 1,26 ; Hôtel-de-Ville : 1,24 |

<a id="architecture"></a>
## Architecture

L’architecture distingue un ReplicaSet pour Paris (`rs0`) et un pour Lyon (`rs1`), chacun comprenant trois membres de données et un arbitre, ainsi qu’un ReplicaSet pour le serveur de configuration. Le routeur `mongos` sert de point d’entrée du cluster. Le sharding utilise `property_city` comme clé de partitionnement et associe les plages de villes aux zones Paris et Lyon. Les imports du scénario shardé passent par `mongos`.

<a id="fichiers-et-outils"></a>
## Fichiers et outils

- `notebook_projet_7_ulesie_sebastien.ipynb` : analyses et requêtes.
- `donnees/listings_Paris+(1).csv` et `donnees/listings_Lyon+(1).csv` : données des annonces.
- `donnees/Data+Dictionary+(1).xlsx` : dictionnaire de données.
- `donnees/quartier_paris.geojson` : données géographiques des quartiers parisiens.
- `fonctions/cleaning_df.py`, `fonctions/migration_to_mongodb.py`, `fonctions/connexion_mongodb.py` : modules de préparation, d’import et de connexion MongoDB.
- `noscites_db.locations_courtes_durees.json` : export JSON de la collection combinée.

Technologies : Python, pandas, NumPy, Polars, MongoDB Compass, Docker, PyMongo et Power BI. MongoDB Server utilise `mongod`; le shell MongoDB est `mongosh`; le routeur du cluster est `mongos`; MongoDB Database Tools comprend `mongoimport`.

<a id="execution"></a>
## Exécution

Le projet utilise une instance MongoDB locale, les fichiers de données et les modules `fonctions` du projet. Démarrer le conteneur MongoDB local avec :

```text
docker start mongo
```

Ouvrir le fichier d’analyses dans Jupyter et exécuter les cellules. La connexion Python à MongoDB utilise `mongodb://localhost:27017/`. La configuration des ReplicaSets et du sharding s’effectue au moyen de processus MongoDB distincts.

<a id="en"></a>
# Design and analysis of a NoSQL database

[Français](#fr) | [English](#en)

A MongoDB design and analysis project focused on short-term rental listings in Paris and Lyon, their analysis, and making them available to an analysis team.

## Contents

- [Context and objective](#context-and-objective)
- [Data](#data)
- [Method](#method)
- [Results](#results)
- [Architecture](#architecture-1)
- [Files and tools](#files-and-tools-1)
- [Running the project](#running-the-project)

<a id="context-and-objective"></a>
## Context and objective

NosCités is an association that collects rental platform data to inform debate about the platforms’ impact on housing supply. The project covers restoring Paris data after an incident, analyzing the data, making it available to an analysis team, and studying a resilient, distributed MongoDB architecture.

<a id="data"></a>
## Data

The data includes Paris and Lyon listings, a data dictionary, and Paris neighbourhoods. Fields include room type, neighbourhood, host, availability, and reviews. Documents are semi-structured and include nested or variable fields such as amenities. The Paris listings include last-scraped dates in June 2024.

The `property_city` field distinguishes listings from the two cities, using the values `Paris` and `Lyon`.

<a id="method"></a>
## Method

1. Load the Paris data into a DataFrame, consult the data dictionary, and import the documents into MongoDB.
2. Query the collection with MongoDB aggregations and compute grouped statistics with Polars. Queries cover room types, hosts, reviews, monthly reviews, and neighbourhoods.
3. Connect MongoDB to Power BI through Python and use a measure for average monthly reviews.
4. Add the Lyon data, populate `property_city`, and export the combined collection as JSON.
5. Configure ReplicaSets, a config server, and a sharded cluster with `mongos` as the router. Use `property_city` as the shard key and associate zones with Paris and Lyon.

<a id="results"></a>
## Results

| Measure | Result |
|-|-|
| Paris listings | 95,885 |
| Listings with `has_availability: true` | 90,173 |
| Lyon listings | 9,973 |
| Listings from both cities | 105,858 |
| Listings by room type | Entire home or apartment: 85,733; private room: 8,975; hotel room: 776; shared room: 401 |
| Five listings with the most reviews | 3,067; 2,620; 2,294; 2,105; 2,048 reviews |
| Distinct hosts | 71,979 |
| Instant bookable | 22,094 listings, or 23.04% |
| Hosts with more than 100 listings | 24, or 0.03% of hosts |
| Distinct superhosts | 10,027, or 13.93% of hosts |
| Mean `reviews_per_month` by room type | Shared room: 1.92; entire home or apartment: 1.10; private room: 1.30; hotel room: 1.09 |
| Median number of reviews, all listings | 3.0 |
| Median number of reviews by room type | Private room: 3.0; shared room: 4.0; entire home or apartment: 3.0; hotel room: 5.0 |
| Paris neighbourhood with the most listings | Buttes-Montmartre: 10,555 |
| Listings in Popincourt | 8,430 |
| Listings in Vaugirard | 7,802 |
| Five neighbourhoods with the highest mean `reviews_per_month` | Bourse: 1.58; Louvre: 1.38; Élysée: 1.32; Temple: 1.26; Hôtel-de-Ville: 1.24 |

<a id="architecture-1"></a>
## Architecture

The architecture separates a Paris ReplicaSet (`rs0`) and a Lyon ReplicaSet (`rs1`), each with three data-bearing members and an arbiter, alongside a ReplicaSet for the config server. The `mongos` router is the cluster entry point. Sharding uses `property_city` as the shard key and associates city ranges with the Paris and Lyon zones. Imports in the sharded setup go through `mongos`.

<a id="files-and-tools-1"></a>
## Files and tools

- `notebook_projet_7_ulesie_sebastien.ipynb`: analyses and queries.
- `donnees/listings_Paris+(1).csv` and `donnees/listings_Lyon+(1).csv`: listing data.
- `donnees/Data+Dictionary+(1).xlsx`: data dictionary.
- `donnees/quartier_paris.geojson`: geographic data for Paris neighbourhoods.
- `fonctions/cleaning_df.py`, `fonctions/migration_to_mongodb.py`, `fonctions/connexion_mongodb.py`: data preparation, import, and MongoDB connection modules.
- `noscites_db.locations_courtes_durees.json`: JSON export of the combined collection.

Technologies: Python, pandas, NumPy, Polars, MongoDB Compass, Docker, PyMongo, and Power BI. MongoDB Server uses `mongod`; the MongoDB shell is `mongosh`; the cluster router is `mongos`; MongoDB Database Tools includes `mongoimport`.

<a id="running-the-project"></a>
## Running the project

The project uses a local MongoDB instance, the data files, and the project `fonctions` modules. Start the local MongoDB container with:

```text
docker start mongo
```

Open the analysis file in Jupyter and run the cells. The Python connection to MongoDB uses `mongodb://localhost:27017/`. ReplicaSet and sharding configuration uses separate MongoDB processes.
