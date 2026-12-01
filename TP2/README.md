# Prédiction de la Gravité des Accidents Routiers avec PySpark
## Adam FAR Info FISE

Ce projet implémente un pipeline complet de traitement massif de données (**Big Data**) et d'apprentissage automatique (**Machine Learning**) sous **Apache Spark (PySpark)**. L'étude porte sur l'historique des accidents de la route survenus en Australie-Méridionale entre 2012 et 2019 (données ouvertes du *Department of Planning, Transport and Infrastructure* — DPTI).

L'objectif est de prédire la probabilité qu'un sinistre entraîne des blessures graves ou un décès (`3: SI` ou `4: Fatal`) à partir des conditions environnementales, infrastructurelles et des caractéristiques des véhicules impliqués.

---

## Architecture du Pipeline

Le notebook (`Pipeline_ML_Securite_Routiere_PySpark.ipynb`) est structuré selon les 7 étapes standard d'un projet Data Science en production :

1. **DATA (Ingestion)** : Chargement parallèle des fichiers CSV bruts (`crash_data` et `units_data`) et contrôle de volumétrie.
2. **EDA (Exploratory Data Analysis)** : Analyse de la distribution de la cible (`CSEF Severity`), étude de l'impact combiné de la zone géographique (`Stats Area`) et de la luminosité (`DayNight`), et visualisation de la tendance annuelle (2012–2019).
3. **PRÉTRAITEMENT (Nettoyage)** : Typage numérique (`Area Speed`, `Total Units`, `Age`), encodage binaire des facteurs toxicologiques (`DUI Involved`, `Drugs Involved`) et filtrage des valeurs manquantes.
4. **TRANSFORMATION (Feature Engineering)** : Agrégation des caractéristiques des unités au niveau de chaque accident (`Max_Age`, `Has_Unlicenced`, `Has_Motorcycle`), création de variables temporelles (`Is_Weekend`), encodage catégoriel (`StringIndexer`, `OneHotEncoder`), assemblage vectoriel (`VectorAssembler`) et normalisation (`StandardScaler`).
5. **ML (Modélisation)** : Séparation aléatoire (`80 %` apprentissage / `20 %` test) et entraînement distribué d'un modèle `RandomForestClassifier` encapsulé dans un `Pipeline` Spark ML.
6. **EVAL (Évaluation)** : Mesure des performances sur le jeu de test via les métriques `AUC-ROC`, `Accuracy`, `F1-Score` et génération de la matrice de confusion.
7. **DÉPLOYER (Mise en production)** : Sérialisation du `PipelineModel` complet sur disque, rechargement et simulation d'inférence avec calcul de probabilité de risque sur de nouveaux signalements.

---

## Structure du Répertoire

```text
├── crash_data/                                      # Fichiers CSV des accidents (2012-2019)
├── units_data/                                      # Fichiers CSV des véhicules et usagers impliqués
├── models/
│   └── sa_crash_severity_rf_pipeline/               # Artefact du PipelineModel sauvegardé
├── Pipeline_ML_Securite_Routiere_PySpark.ipynb      # Notebook principal
└── README.md                                        # Documentation du projet
```

---

## Données Utilisées

Les données proviennent des registres officiels de sécurité routière d'Australie-Méridionale :
* **`crash_data` (~127 672 enregistrements)** : localisation, date/heure, limitation de vitesse (`Area Speed`), configuration de la chaussée (`Position Type`, `Road Surface`), conditions météo, luminosité (`DayNight`), facteurs aggravants (`DUI Involved`, `Drugs Involved`) et bilan humain (`CSEF Severity`).
* **`units_data` (~272 591 enregistrements)** : type d'unité (`Unit Type`), âge et sexe du conducteur, statut du permis de conduire (`Licence Type`), année et État d'immatriculation.

---

## Prérequis et Installation

### Technologies requises
* **Python** 3.10+
* **Java (JDK)** 8, 11 ou 17 (requis pour l'exécution de la JVM Spark)
* **Apache Spark / PySpark** 3.4+
* **Pandas** & **Matplotlib** (pour la restitution graphique des résultats agrégés)

### Installation des dépendances
```bash
pip install pyspark pandas matplotlib jupyter
```

---

## Exécution du Projet

1. Placez les fichiers CSV sources dans les dossiers `./crash_data/` et `./units_data/` à la racine du projet.
2. Lancez Jupyter Notebook ou JupyterLab :
   ```bash
   jupyter notebook Pipeline_ML_Securite_Routiere_PySpark.ipynb
   ```
3. Exécutez les cellules séquentiellement de l'étape 1 à l'étape 7. Le modèle entraîné sera automatiquement exporté dans `./models/sa_crash_severity_rf_pipeline`.