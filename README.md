# DataCo-Azure-Forecasting — Prévision de la consommation électrique sur Microsoft Azure

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?logo=microsoftazure&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-FF6F00)
![Data Engineering](https://img.shields.io/badge/Data_Engineering-2563EB)

## Table des matières

- [Introduction](#introduction)
- [Objectifs du projet](#objectifs-du-projet)
- [Architecture globale](#architecture-globale)
- [Technologies utilisées](#technologies-utilisées)
- [Présentation du dataset](#présentation-du-dataset)

### Mise en œuvre du projet

- [Étape 1 : Ingestion des données](#étape-1--ingestion-des-données)
- [Étape 2 : Organisation du Data Lake](#étape-2--organisation-du-data-lake)
- [Étape 3 : Configuration d'Azure Machine Learning](#étape-3--configuration-dazure-machine-learning)
- [Étape 4 : Création du Dataset](#étape-4--création-du-dataset)
- [Étape 5 : Développement du Pipeline dans Designer](#étape-5--développement-du-pipeline-dans-designer)
- [Étape 6 : Nettoyage des données](#étape-6--nettoyage-des-données)
- [Étape 7 : Feature Engineering](#étape-7--feature-engineering)
- [Étape 8 : Préparation pour l'entraînement](#étape-8--préparation-pour-lentraînement)
- [Étape 9 : Entraînement du modèle](#étape-9--entraînement-du-modèle)
- [Étape 10 : Évaluation du modèle](#étape-10--évaluation-du-modèle)
- [Étape 11 : Enregistrement du modèle](#étape-11--enregistrement-du-modèle)
- [Étape 12 : Création du pipeline d'inférence](#étape-12--création-du-pipeline-dinférence)

### Gouvernance et livrables

- [Gouvernance des données](#gouvernance-des-données)
- [Difficultés rencontrées et solutions](#difficultés-rencontrées-et-solutions)
- [Conclusion et perspectives](#conclusion-et-perspectives)

## Introduction

Dans le cadre du projet DataCo-Azure-Forecasting, je dois mettre en place un pipeline de données et de Machine Learning sur Microsoft Azure. Le but est de prévoir la consommation électrique à partir de données historiques horaires.

Le projet commence par l'ingestion d'un fichier CSV. Les données sont ensuite stockées dans un Data Lake, nettoyées et transformées avant d'être utilisées pour entraîner un modèle de régression. Enfin, un pipeline d'inférence permet de générer des prédictions à partir de nouvelles dates.

Le projet prend également en compte la qualité, la sécurité, l'intégrité et la traçabilité des données.

## Objectifs du projet

- Ingérer les données avec Azure Data Factory.
- Stocker et organiser les données dans Azure Data Lake Storage Gen2.
- Configurer un environnement Azure Machine Learning.
- Nettoyer les données et créer des variables temporelles.
- Entraîner et évaluer un modèle de régression.
- Enregistrer le modèle et tester un pipeline d'inférence.
- Documenter la gouvernance et le catalogue des données.

## Architecture globale

L'architecture est composée de trois parties : l'ingestion et le stockage des données, la préparation et l'entraînement du modèle, puis l'inférence.

```mermaid
flowchart TD
    A["Fichier CSV : PJME_hourly.csv"] --> B["Conteneur source"]
    B --> C["Azure Data Factory : Copy Data"]
    C --> D["ADLS Gen2 : dataco/raw"]
    D --> E["Azure ML Datastore et Data Asset"]
    E --> F["Nettoyage et Feature Engineering"]
    F --> G["Split Data : 80/20 prévu"]
    G --> H["Train Model : Decision Forest Regression"]
    G --> I["Score Model : données de test"]
    H --> I
    I --> J["Evaluate Model"]
    H --> K["Modèle enregistré"]
    L["Nouvelles dates"] --> M["Pipeline d'inférence"]
    K --> M
    M --> N["Prévisions en MW"]
```

Azure Data Factory assure la copie des données. Azure Data Lake Storage Gen2 conserve les fichiers bruts. Azure Machine Learning Designer permet de créer les pipelines visuellement. Le Compute Cluster fournit les ressources de calcul nécessaires à leur exécution.

## Technologies utilisées

| Technologie | Rôle |
|---|---|
| Microsoft Azure | Plateforme cloud |
| Azure Data Factory (ADF) | Ingestion et orchestration |
| Azure Data Lake Storage Gen2 | Stockage des fichiers |
| Azure Machine Learning | Gestion des données, entraînement et inférence |
| Azure ML Designer | Création visuelle des pipelines ML |
| Azure Compute Cluster | Exécution des traitements |
| Azure Key Vault | Gestion des secrets du workspace |
| Application Insights | Suivi et diagnostic du workspace |
| Python et Pandas | Transformation des données |
| Decision Forest Regression | Modèle de régression |
| GitHub et Markdown | Documentation et partage des livrables |


## Présentation du dataset

Le fichier utilisé est `PJME_hourly.csv`. Il contient des mesures historiques de la demande électrique, exprimées en mégawatts (MW), associées à des dates et heures.

| Caractéristique | Valeur |
|---|---|
| Format | CSV avec en-tête |
| Séparateur | Virgule |
| Nombre de lignes ingérées | 145 366 |
| Nombre de colonnes initiales | 2 |
| Fréquence attendue | Horaire |
| Source | Fichier fourni pour le projet |
| Source externe et licence | À confirmer |

| Colonne | Type | Description |
|---|---|---|
| `Datetime` | DateTime | Date et heure de la mesure |
| `PJME_MW` | Float | Puissance électrique mesurée en MW (variable cible) |

![Aperçu du dataset](screenshots/40-dataset-data-preview.png)

*Figure 1 — Aperçu des données dans Azure Machine Learning.*

## Étape 1 : Ingestion des données

### Objectif

Copier le fichier CSV depuis le conteneur source vers le Data Lake à l'aide d'Azure Data Factory, puis vérifier le résultat de la copie.

### Mise en œuvre

J'ai créé une ressource Azure Data Factory et configuré une connexion vers le compte de stockage. J'ai ensuite utilisé l'assistant Copy Data pour définir le fichier source, le dossier de destination et le format des données.

![Configuration du pipeline](screenshots/19-pipeline-summary.png)

*Figure 2 — Résumé de la configuration du pipeline d'ingestion.*

### Résultats obtenus

Le pipeline a été exécuté avec succès.

![Résultats de Copy Data](screenshots/22-copy-data-execution-details.png)

*Figure 3 — Résultats de l'activité Copy Data et contrôle de cohérence.*

Le nombre de lignes lues est égal au nombre de lignes écrites. Aucune perte de lignes n'a été constatée pendant cette copie.

## Étape 2 : Organisation du Data Lake

### Objectif

Centraliser les données brutes dans un stockage adapté aux traitements Data Engineering et organiser les fichiers selon leur date d'ingestion.

### Configuration du stockage

Le compte de stockage a été préparé avant l'exécution de l'ingestion.

![Configuration du stockage](screenshots/02-storage-configuration.png)

*Figure 4 — Configuration du compte de stockage.*

![Activation du namespace hiérarchique](screenshots/03-hierarchical-namespace.png)

*Figure 5 — Activation du Hierarchical Namespace pour ADLS Gen2.*

### Organisation des fichiers

```text
stdatacoproject/
├── source/
│   └── PJME_hourly.csv
└── dataco/
    └── raw/
        └── 2026/
            └── 11/
                └── 26/
                    └── PJME_hourly.csv
```

Le conteneur `source` conserve le fichier initial. Le conteneur `dataco` contient les données ingérées. Le chemin suit le format `raw/YYYY/MM/DD/` afin de faciliter la traçabilité.

![Données brutes dans le Data Lake](screenshots/23-raw-data-storage.png)

*Figure 6 — Fichier ingéré dans le dossier raw.*

Le chemin a été configuré avec une date fixe pour cette exécution. Une amélioration serait de générer automatiquement le chemin à chaque ingestion.

## Étape 3 : Configuration d'Azure Machine Learning

### Objectif

Créer l'environnement nécessaire pour accéder aux données, exécuter les traitements et entraîner le modèle.

### Workspace

J'ai créé un workspace Azure Machine Learning nommé `ml-dataco-project` dans la région North Europe. Le workspace est associé à un compte de stockage, un Key Vault et Application Insights.

![Configuration du workspace](screenshots/25-ml-workspace-configuration.png)

*Figure 7 — Configuration du workspace Azure Machine Learning.*

### Datastore

Le datastore permet à Azure Machine Learning d'accéder aux fichiers présents dans le compte de stockage.

| Paramètre | Valeur |
|---|---|
| Nom | `ds_dataco_lake` |
| Compte de stockage | `stdatacoproject` |
| Conteneur | `dataco` |
| Type de connexion utilisé | Azure Blob Storage |
| Authentification | Clé du compte de stockage |

Le compte de stockage possède le Hierarchical Namespace activé. La connexion a été créée avec le type Azure Blob Storage à cause des contraintes d'authentification rencontrées dans l'interface.

![Création du datastore](screenshots/33-datastore-creation.png)

*Figure 8 — Connexion du datastore au compte de stockage.*

### Compute Cluster

| Paramètre | Valeur |
|---|---|
| Nom | `cpu-dataco` |
| Taille de VM | `Standard_DS11_v2` |
| Processeurs | 2 vCPU |
| Mémoire | 14 Go |
| Type | CPU, dédié |
| Région | West Europe |
| Nombre minimum de nœuds | 0 |
| Nombre maximum de nœuds | 1 |
| Temps d'inactivité avant réduction | 120 secondes |

![Configuration du cluster](screenshots/35-compute-cluster-autoscaling.png)

*Figure 9 — Configuration de la mise à l'échelle automatique.*

La région West Europe a été utilisée parce que le quota disponible dans North Europe ne permettait pas de créer le cluster demandé. Le minimum de zéro nœud permet de réduire les coûts lorsque le cluster est inactif.

## Étape 4 : Création du Dataset

### Objectif

Créer une ressource de données versionnée dans Azure Machine Learning pour pouvoir l'utiliser dans Designer.

J'ai créé un dataset tabulaire à partir du fichier CSV stocké dans le Data Lake. Le schéma a été configuré pour reconnaître la colonne `Datetime` comme date et `PJME_MW` comme valeur numérique.

| Paramètre | Valeur |
|---|---|
| Nom | `pjme_hourly` |
| Version | 1 |
| Type | Tabulaire (affiché comme MLTable) |
| Datastore | `ds_dataco_lake` |
| Chemin | `raw/2026/11/26/PJME_hourly.csv` |
| Format de date | `%Y-%m-%d %H:%M:%S` |

![Schéma du dataset](screenshots/41-dataset-schema.png)

*Figure 10 — Configuration des types de données.*

Le dataset est ensuite disponible comme entrée du pipeline Machine Learning.

## Étape 5 : Développement du Pipeline dans Designer

### Objectif

Créer un pipeline visuel qui regroupe les différentes étapes de préparation, d'entraînement et d'évaluation.

J'ai utilisé Azure ML Designer (composants classiques) pour connecter les composants et définir le parcours des données.

Le pipeline `dataco_training_pipeline` contient les composants suivants :

| Composant | Rôle |
|---|---|
| Summarize Data | Analyse descriptive des données initiales |
| Clean Missing Data | Traitement des valeurs manquantes |
| Remove Duplicate Rows | Suppression des doublons |
| Edit Metadata | Configuration des types |
| Execute Python Script | Création des variables temporelles |
| Select Columns in Dataset | Sélection des variables utiles |
| Split Data | Séparation entraînement/test |
| Decision Forest Regression | Définition de l'algorithme |
| Train Model | Entraînement du modèle |
| Score Model | Prédictions sur le test |
| Evaluate Model | Calcul des métriques |

Summarize Data est une branche d'analyse séparée. Les autres composants forment le parcours de préparation et de Machine Learning.

![Pipeline de préparation](screenshots/51-data-preprocessing-pipeline.png)

*Figure 11 — Organisation des composants de préparation des données.*

## Étape 6 : Nettoyage des données

### Objectif

Améliorer la qualité des données avant l'entraînement du modèle.

### Traitement des valeurs manquantes

J'ai utilisé Clean Missing Data sur les colonnes `Datetime` et `PJME_MW`. Le traitement retenu consiste à supprimer les lignes contenant des valeurs manquantes dans les colonnes sélectionnées.

![Configuration du nettoyage](screenshots/45-clean-missing-data-configuration.png)

*Figure 12 — Configuration du traitement des valeurs manquantes.*

### Suppression des doublons et validation des types

Le composant Remove Duplicate Rows permet de supprimer les lignes répétées. Le composant Edit Metadata permet de définir `Datetime` comme une variable de type DateTime.

![Suppression des doublons](screenshots/46-remove-duplicate-rows.png)

*Figure 13 — Configuration de la suppression des doublons.*

## Étape 7 : Feature Engineering

### Objectif

Transformer la colonne `Datetime` en plusieurs variables numériques que le modèle peut utiliser pour apprendre les habitudes de consommation selon l'heure, le jour ou la période de l'année.

J'ai utilisé le composant Execute Python Script avec Pandas. Les données sont d'abord triées par date, puis six variables temporelles sont créées.

```python
import pandas as pd


def azureml_main(dataframe1=None, dataframe2=None):
    df = dataframe1.copy()
    df["Datetime"] = pd.to_datetime(df["Datetime"])
    df = df.sort_values("Datetime").reset_index(drop=True)

    df["Hour"] = df["Datetime"].dt.hour
    df["Daysofweek"] = df["Datetime"].dt.dayofweek
    df["Month"] = df["Datetime"].dt.month
    df["Quarter"] = df["Datetime"].dt.quarter
    df["Year"] = df["Datetime"].dt.year
    df["Dayofyear"] = df["Datetime"].dt.dayofyear

    return df,
```

![Script de Feature Engineering](screenshots/48-feature-engineering-python.png)

*Figure 14 — Transformation des dates dans Azure ML Designer.*

Le script produit six nouvelles colonnes. Ces variables aident le modèle à identifier les variations de consommation au cours du temps.

## Étape 8 : Préparation pour l'entraînement

### Objectif

Sélectionner les variables utiles et séparer les données d'entraînement des données de test.

### Sélection des colonnes

Le composant Select Columns in Dataset conserve les six variables temporelles et la variable cible `PJME_MW`. La colonne originale `Datetime` n'est pas utilisée directement par le modèle.

| Type | Colonnes |
|---|---|
| Variables d'entrée (X) | `Hour`, `Daysofweek`, `Month`, `Quarter`, `Year`, `Dayofyear` |
| Variable cible (y) | `PJME_MW` |

### Séparation des données

Le découpage prévu est de 80 % pour l'entraînement et 20 % pour le test. Pour une prévision temporelle, il faut conserver les données les plus anciennes pour l'entraînement et les plus récentes pour le test, sans mélange aléatoire.

![Configuration du Split Data](screenshots/50-temporal-split-configuration.png)

*Figure 15 — Configuration du découpage des données.*

Le script trie les données par date avant le découpage. Il reste à confirmer le paramètre Randomized et les dates limites des deux ensembles à partir des preuves sauvegardées, afin de valider le caractère chronologique du split.

## Étape 9 : Entraînement du modèle

### Objectif

Entraîner un modèle capable de prédire la puissance électrique à partir des variables temporelles.

J'ai choisi Decision Forest Regression. Cet algorithme utilise plusieurs arbres de décision pour produire une estimation numérique. Il permet de modéliser des relations non linéaires entre les variables temporelles et la demande électrique.

Le composant Train Model reçoit l'algorithme et les données d'entraînement. Le modèle obtenu est connecté à Score Model, qui reçoit également les données de test.

![Pipeline d'entraînement](screenshots/53-1model-training-pipeline.png)

*Figure 16 — Pipeline complet d'entraînement et d'évaluation.*

L'exécution du pipeline d'entraînement s'est terminée avec succès.

## Étape 10 : Évaluation du modèle

### Objectif

Mesurer la performance du modèle à partir des prédictions obtenues sur les données de test.

J'ai utilisé Score Model pour calculer les prédictions et Evaluate Model pour obtenir les métriques de régression.

### Résultats obtenus

| Métrique | Résultat |
|---|---:|
| MAE — Mean Absolute Error | 3 363,284 MW |
| RMSE — Root Mean Squared Error | 4 599,823 MW |
| RAE — Relative Absolute Error | 0,6673300 |
| RSE — Relative Squared Error | 0,5024911 |
| R² — Coefficient de détermination | 0,4975089 |

![Résultats de l'évaluation](screenshots/57-model-evaluation-results.png)

*Figure 17 — Métriques obtenues dans Evaluate Model.*

### Interprétation

La MAE indique que l'erreur absolue moyenne des prédictions est d'environ 3 363 MW. La RMSE est plus élevée, car elle pénalise davantage les erreurs importantes.

Le coefficient R² est proche de 0,498. Le modèle explique environ 49,75 % de la variance observée dans les données de test. Il ne s'agit pas d'un taux d'exactitude. Le résultat constitue une première base de comparaison, mais le modèle reste perfectible.

Une amélioration serait de tester d'autres modèles et d'ajouter des variables comme les consommations des heures ou des jours précédents, en évitant les fuites de données. La validation chronologique doit également être confirmée avant de généraliser les résultats à de futures périodes.

## Étape 11 : Enregistrement du modèle

### Objectif

Conserver le modèle entraîné pour pouvoir le réutiliser sans refaire l'entraînement.

Après l'exécution du pipeline, j'ai utilisé les sorties de Train Model pour enregistrer le modèle et créer une ressource nommée `forecastingmodelv1`. La version utilisée dans le pipeline d'inférence est la version 1.

![Enregistrement du modèle](screenshots/60-1model-registry-success.png)

*Figure 18 — Ressource enregistrée pour réutilisation du modèle.*

L'export Train Model a également été téléchargé afin de conserver une copie locale. Le format de sortie du modèle classique Azure ML est spécifique au composant ; ce n'est pas un modèle Python scikit-learn directement réutilisable.

## Étape 12 : Création du pipeline d'inférence

### Objectif

Réutiliser le modèle entraîné pour produire des prédictions à partir de nouvelles dates, sans relancer l'entraînement.

J'ai créé un pipeline d'inférence à partir du pipeline d'entraînement. Le pipeline utilise les mêmes transformations temporelles, mais ne nécessite pas la colonne cible `PJME_MW` en entrée.

Le pipeline contient une entrée de test (Enter Data Manually), Edit Metadata, Execute Python Script, Select Columns et Score Model. Les composants Web Service Input et Web Service Output préparent l'utilisation éventuelle comme service web.

![Pipeline d'inférence](screenshots/63-inference-pipeline-final.png)

*Figure 19 — Architecture du pipeline d'inférence.*

![Exécution du pipeline](screenshots/68-inference-pipeline-completed.png)

*Figure 20 — Exécution réussie du pipeline d'inférence.*

### Résultats des prédictions

J'ai testé le pipeline avec trois dates du 4 août 2018.

| Date et heure | Puissance prédite (MW) |
|---|---:|
| 2018-08-04 08:00:00 | 27 093,500 |
| 2018-08-04 12:00:00 | 31 899,875 |
| 2018-08-04 18:00:00 | 33 893,875 |

![Résultats de l'inférence](screenshots/69-inference-predictions.png)

*Figure 21 — Prédictions générées par Score Model.*

Le pipeline d'inférence a été exécuté avec succès et a généré trois valeurs numériques. Ces valeurs montrent que le pipeline fonctionne techniquement ; elles ne constituent pas une mesure supplémentaire de précision, car les valeurs réelles correspondantes n'ont pas été comparées ici.

Aucun endpoint en ligne n'a été déployé. Le test a été effectué dans Azure ML Designer.

---
## Gouvernance des données

### Objectif

La gouvernance des données regroupe les règles qui permettent de gérer les données de façon fiable et sécurisée. Dans ce projet, elle concerne la qualité, la sécurité, l'intégrité, la traçabilité et le catalogue des données.

### 1. Politique de qualité des données

| Règle | Mise en œuvre | État |
|---|---|---|
| Vérifier le format et les colonnes | Prévisualisation CSV et configuration du dataset | Réalisé |
| Analyser les données | Summarize Data | Exécuté |
| Traiter les valeurs manquantes | Clean Missing Data | Exécuté |
| Supprimer les doublons | Remove Duplicate Rows | Exécuté |
| Vérifier les types | Edit Metadata | Exécuté |
| Respecter l'ordre temporel | Tri par date et découpage prévu sans mélange | Split à vérifier |
| Contrôler les dates et valeurs anormales | Audit complémentaire | Recommandé |

Les preuves de nettoyage sont présentées à l'[étape 6](#étape-6--nettoyage-des-données). Les statistiques exactes du nettoyage ne sont pas présentées dans ce rapport, car elles restent à confirmer.

### 2. Politique de sécurité des données

| Mesure | Configuration ou règle | État |
|---|---|---|
| Accès anonyme | Désactivé ; conteneurs privés | Configuré |
| Transfert sécurisé | HTTPS obligatoire | Configuré |
| TLS | Version minimale 1.2 | Configuré |
| Chiffrement au repos | Clés gérées par Microsoft | Configuré |
| Suppression réversible des blobs | 7 jours | Configuré |
| Authentification au stockage | Account Key | Utilisé |
| Confidentialité | Ne pas partager les clés ou jetons | Règle à respecter |
| Managed Identity et RBAC | Accès selon le principe du moindre privilège | Recommandé |
| Restriction du réseau | Accès réseau public autorisé dans le lab ; restriction recommandée | À améliorer |

![Sécurité du compte de stockage](screenshots/06-storage-security.png)

*Figure 22 — Configuration des paramètres de sécurité.*

![Chiffrement des données](screenshots/07-storage-encryption.png)

*Figure 23 — Configuration du chiffrement au repos.*

La clé de stockage a été utilisée en raison des limites d'autorisation rencontrées dans le projet pédagogique. En production, il est préférable de privilégier les identités managées et des autorisations limitées aux opérations nécessaires.

### 3. Politique d'intégrité des données

Les résultats de Copy Data montrent que 145 366 lignes ont été lues et que 145 366 lignes ont été écrites. Le contrôle de cohérence affiché par ADF a réussi (voir [Étape 1](#étape-1--ingestion-des-données)).

Le fichier brut est conservé séparément des traitements Machine Learning. La copie au format DelimitedText peut modifier la représentation du CSV sans changer le nombre de lignes ; ce contrôle ne démontre donc pas une identité octet par octet.

Pour renforcer l'intégrité, il serait utile de comparer les valeurs des fichiers source et destination, puis de conserver une empreinte SHA-256 de chaque version du fichier pour détecter les modifications ultérieures.

### 4. Catalogue de données

Le catalogue centralise les informations sur le dataset et facilite son utilisation par les personnes qui travaillent sur le projet.

| Métadonnée | Valeur |
|---|---|
| Identifiant | DATA-001 |
| Nom | `pjme_hourly` |
| Description | Historique de puissance électrique horaire |
| Source | `PJME_hourly.csv`, fourni pour le projet |
| URL et licence originales | À confirmer |
| Format | CSV |
| Fréquence attendue | Horaire |
| Nombre de lignes ingérées | 145 366 |
| Colonnes brutes | 2 |
| Date d'ingestion | 26/11/2026 |
| Compte de stockage | `stdatacoproject` |
| Conteneur | `dataco` |
| Chemin | `raw/2026/11/26/PJME_hourly.csv` |
| Région de stockage | North Europe |
| Pipeline d'ingestion | `pipeline_ingestion_pjme` |
| Datastore | `ds_dataco_lake` |
| Version | 1 |
| Classification proposée | Données énergétiques agrégées |
| Responsable du catalogue proposé | Responsable du projet DataCo |
| Utilisation | Préparation, entraînement et évaluation du modèle |

Le catalogue doit être mis à jour à chaque changement de source, de schéma, de version ou de traitement.

### 5. Dictionnaire de données

Le dictionnaire décrit chaque variable utilisée dans le projet.

| Variable | Type | Description | Domaine ou unité |
|---|---|---|---|
| `Datetime` | DateTime | Date et heure de la mesure | Date valide |
| `PJME_MW` | Float | Puissance mesurée, variable cible | MW, valeur non négative attendue |
| `Hour` | Integer | Heure de la journée | 0 à 23 |
| `Daysofweek` | Integer | Jour de la semaine | 0 (lundi) à 6 (dimanche) |
| `Month` | Integer | Mois | 1 à 12 |
| `Quarter` | Integer | Trimestre | 1 à 4 |
| `Year` | Integer | Année | Année de la mesure |
| `Dayofyear` | Integer | Numéro du jour dans l'année | 1 à 366 |
| `Scored Labels` | Float | Prédiction du modèle | MW |

### 6. Traçabilité des données (Data Lineage)

```mermaid
flowchart LR
    A["CSV source"] --> B["ADF Copy Data"]
    B --> C["ADLS raw daté"]
    C --> D["Dataset v1"]
    D --> E["Nettoyage et transformation"]
    E --> F["Entraînement"]
    F --> G["Modèle v1"]
    G --> H["Inférence"]
```

La traçabilité repose sur le chemin daté du fichier brut, la version du dataset, les noms des jobs et les captures des pipelines présentées dans ce rapport. Le modèle utilisé pour l'inférence est également identifié par sa version.

### 7. Protection des données et RGPD

D'après le schéma connu, les données contiennent uniquement des dates et des mesures agrégées de puissance électrique. Aucun identifiant personnel direct n'apparaît dans les deux colonnes initiales.

Les mesures de protection mises en place comprennent le chiffrement, l'authentification et la désactivation de l'accès anonyme. Les secrets Azure ne doivent jamais être publiés sur GitHub. Il faut aussi vérifier les conditions d'utilisation du dataset avant de le redistribuer.

Ces mesures ne suffisent pas à démontrer une conformité complète au RGPD. La présence éventuelle de données personnelles dans les autres ressources, la source des données et les conditions de conservation doivent être vérifiées si le projet évolue vers un usage réel.

### 8. Limites de la gouvernance

Le catalogue est documenté directement dans ce rapport Markdown. Microsoft Purview n'a pas été déployé et aucune politique Azure Policy supplémentaire n'est présentée comme appliquée. L'accès à Azure étant terminé, les contrôles non vérifiés sont indiqués comme tels.

## Organisation du repository

Le repository GitHub contient le rapport du projet et les captures d'écran des différentes étapes réalisées sur Azure.

```text
DataCo-Azure-Forecasting/
├── README.md
└── screenshots/
```

| Élément | Description |
|---|---|
| `README.md` | Rapport complet : architecture, configurations, étapes de réalisation, résultats et gouvernance des données. |
| `screenshots/` | Captures d'écran illustrant les configurations, les pipelines et les résultats obtenus sur Azure. |

Les exports Azure, les journaux d'exécution, le modèle entraîné et les scripts séparés ne sont pas publiés dans ce repository afin de limiter l'exposition d'informations internes. Le rapport présente les configurations, les transformations et les résultats à l'aide du texte et des captures d'écran.

Les captures doivent être vérifiées et les informations confidentielles masquées avant publication.

## Difficultés rencontrées et solutions

| Difficulté | Solution utilisée |
|---|---|
| Quota CPU insuffisant dans North Europe | Création du Compute Cluster dans West Europe |
| Connexion au stockage avec Managed Identity non disponible avec les autorisations du lab | Utilisation de l'Account Key |
| Configuration du datastore ADLS Gen2 nécessitant une autre méthode d'authentification | Création d'un datastore Azure Blob Storage vers le compte HNS |
| Préparation des dates pour un modèle de régression | Création des six variables temporelles avec Pandas |
| Durée limitée de l'accès Azure | Sauvegarde des captures et documentation des résultats avant la fermeture de l’accès Azure |

Ces solutions ont permis de terminer les exécutions d'ingestion, d'entraînement et d'inférence. Les choix liés au quota et à l'authentification correspondent aux contraintes du projet pédagogique et devraient être revus en production.

## Conclusion et perspectives

Ce projet m'a permis de découvrir et d'utiliser plusieurs services Microsoft Azure pour construire un pipeline de données et de Machine Learning.

J'ai réussi à ingérer 145 366 lignes avec Azure Data Factory, à organiser les données dans Azure Data Lake Storage Gen2, puis à créer et exécuter un pipeline d'entraînement dans Azure Machine Learning Designer. Le modèle Decision Forest Regression a obtenu un R² de 0,4975089 et le pipeline d'inférence a généré trois prédictions avec succès.

Le projet intègre également des mesures de qualité, de sécurité et de traçabilité, ainsi qu'un catalogue et un dictionnaire de données.
