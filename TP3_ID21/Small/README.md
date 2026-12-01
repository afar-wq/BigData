# TP3 Audit Critique et Correction d'un Pipeline Big Data : Impact des Réseaux Sociaux
## Adam FAR Info FISE 5A


Ce dépôt contient l'analyse critique détaillée d'un notebook Jupyter portant sur le jeu de données **Impact of Social Media on Life** (4 500 étudiants, 16 variables), suivie d'une implémentation corrigée et reproductible du pipeline de Machine Learning.

## 🎯 Objectifs du Projet

1. **Auditer** méthodiquement chaque étape d'un workflow de science des données existant (Chargement, Prétraitement, EDA, Transformation, Modélisation et Évaluation).
2. **Identifier** les erreurs silencieuses, les biais méthodologiques et les fuites de données (*data leakage*) qui faussent les résultats initiaux.
3. **Corriger** le pipeline en appliquant les bonnes pratiques de l'industrie (validation croisée, gestion du déséquilibre des classes, `Pipeline` scikit-learn, métriques adaptées).

---

## 🔍 Synthèse de l'Audit (Partie 1)

Le notebook initial affichait une précision (*accuracy*) trompeuse de **98,3 %** grâce à un réseau de neurones. L'audit a révélé plusieurs problèmes critiques expliquant ce score artificiel :

### 1. Environnement et Reproductibilité
* **Dépendances & Chemins :** Erreur d'exécution dès le démarrage (`ModuleNotFoundError: No module named 'tensorflow'`) et utilisation de chemins de fichiers codés en dur spécifiques à Kaggle.
* **Non-reproductibilité :** Absence de graine aléatoire (`random_state` / `seed`).
* **Cadrage :** Aucune définition préalable de la problématique métier ni de la variable cible (`Overall_Impact`).

### 2. Bugs Critiques de Prétraitement (*Preprocessing*)
* **Erreur d'imputation :** Utilisation de `df[col].fillna(df[col].mean)` sans parenthèses `()`. Les valeurs manquantes ont été remplacées par l'objet méthode Python, convertissant les colonnes numériques `Perceived_Stress_Score` et `Academic_Performance_GPA` en type `object`.
* **Erreur d'encodage de la cible :** Recherche de la modalité inexistante `'Harmful'` au lieu de `'Negative'`, transformant les 165 étudiants concernés en valeurs manquantes (`NaN`).
* **Suppression silencieuse des données :** L'enchaînement de `to_numeric(errors='coerce')` et `dropna()` a silencieusement supprimé **293 lignes (6,5 % du dataset)**, éliminant **100 % de la classe minoritaire `'Negative'`**.

### 3. Analyse Exploratoire (EDA)
* **Oubli de la cible :** Le fort déséquilibre de la variable cible (~82 % / 15 % / 4 %) n'a jamais été détecté.
* **Données manquantes dans les graphiques :** En raison du bug d'imputation, les scores de stress et de GPA ont disparu des statistiques descriptives (`describe()`) et de la matrice de corrélation.
* **Absence d'interprétation :** Aucune analyse textuelle des visualisations ni discussion sur les valeurs extrêmes (ex. : 14 h d'utilisation quotidienne, 3 h de sommeil).

### 4. Modélisation et Évaluation
* **Fuite de données (*Data Leakage*) :** Encodage et imputation réalisés avant la séparation entraînement/test (`train_test_split`).
* **Encodage inadapté :** Variable ordinale (`Social_Comparison_Frequency`) encodée en *One-Hot*.
* **Manque de rigueur :** Absence de modèle de référence (*baseline*), de validation croisée et d'optimisation des hyperparamètres.
* **Métrique trompeuse :** Évaluation basée uniquement sur l'*accuracy* sur un jeu de données amputé de sa classe minoritaire.

---

## 🛠️ Architecture du Projet

```text
├── notebooks/
│   ├── 01_audit_critique.ipynb       # Notebook d'origine annoté (🔎 Analyse critique)
│   └── 02_pipeline_corrige.ipynb     # Implémentation propre et corrigée (Partie 2)
├── data/
│   └── social_media_impact.csv       # Jeu de données brut (4 500 entrées)
├── requirements.txt                  # Dépendances Python nécessaires
└── README.md                         # Documentation du projet
```

---

## 🚀 Installation et Utilisation

### Prérequis
* Python 3.9 ou supérieur
* Jupyter Notebook ou JupyterLab

### Installation
1. Clonez ce dépôt sur votre machine locale :
   ```bash
   git clone <url-du-depot>
   cd <nom-du-dossier>
   ```
2. Créez un environnement virtuel et installez les dépendances :
   ```bash
   python -m venv venv
   source venv/bin/activate  # Sur Windows : venv\Scripts\activate
   pip install -r requirements.txt
   ```

### Exécution
Lancez Jupyter et ouvrez les notebooks dans l'ordre :
```bash
jupyter notebook
```

---

## 💡 Principaux Enseignements

* **La qualité des données prime sur la complexité du modèle :** Un réseau de neurones complexe entraîné sur des données corrompues produit des résultats inutilisables en production.
* **Toujours vérifier les opérations silencieuses :** L'utilisation de paramètres comme `errors='coerce'` suivis de `dropna()` doit systématiquement s'accompagner d'un contrôle du volume de données perdues.
* **Simplicité et efficacité :** Une fois le pipeline corrigé et les 4 500 lignes préservées, une simple **régression logistique** bien régularisée atteint des performances équivalentes ou supérieures au réseau de neurones initial, tout en étant interprétable.