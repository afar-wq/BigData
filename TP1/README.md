# 📊 Étude Comparative : Comptage de Mots (*WordCount*) — Du Séquentiel au Big Data

**Auteur :** FAR Adam (5A Info FISE)  
**Date :** 13/10/2026  

---

## 🎯 Présentation du projet

Ce projet propose une **étude comparative des performances et de l'évolutivité (*scalabilité*)** de quatre approches de traitement de données appliquées au problème classique du comptage d'occurrences de mots (*WordCount*) sur des fichiers texte de tailles croissantes.

L'objectif principal est d'observer les limites des approches séquentielles face à l'augmentation de la volumétrie et d'identifier le seuil à partir duquel les moteurs de traitement distribués deviennent indispensables.

---

## ⚙️ Méthodologies évaluées

Quatre implémentations sont comparées dans le notebook `TP_Comptage_de_mots.ipynb` :

1. **Python séquentiel (`compter_occurrences`)** : lecture linéaire en mémoire et agrégation via un dictionnaire natif (`dict`). Simple et rapide sur de petits volumes, mais limité à un seul cœur CPU et contraint par la mémoire vive.
2. **Pseudo-MapReduce en Python** : émulation logicielle séquentielle reproduisant les trois phases fondamentales du modèle MapReduce :
   * `mapper(ligne)` : émission de paires `(mot, 1)`
   * `shuffle(mapped_data)` : regroupement des valeurs par clé via `defaultdict(list)`
   * `reducer(grouped_data)` : agrégation finale par `sum(valeurs)`
3. **Hadoop MapReduce (Java natif)** : exécution distribuée via HDFS et YARN à l'aide de l'archive officielle `hadoop-mapreduce-examples-3.4.0.jar`.
4. **PySpark (Apache Spark SQL / DataFrame)** : traitement distribué et optimisé en mémoire (`local[*]`) exploitant les transformations DataFrame (`split`, `explode`, `groupBy`, `count`).

---

## 📁 Structure du dépôt

```text
.
├── TP_Comptage_de_mots.ipynb   # Notebook principal contenant les scripts, mesures et analyses
└── README.md                   # Documentation du projet
```

*(Note : les fichiers de données synthétiques `mots500.txt`, `mots2500.txt`, `mots25000000.txt` et `mots50000000.txt` sont générés dynamiquement lors de l'exécution du notebook à partir d'un vocabulaire cyclique de 5 mots : `chat`, `chien`, `oiseau`, `voitures`, `kiwi`.)*

---

## 🛠️ Prérequis et Installation

### 1. Environnement Python
* **Python** $\ge 3.10$ (testé sous Python `3.13.5`)
* **Jupyter Notebook** ou **JupyterLab**
* **PySpark** (pour la partie Spark)

```bash
pip install jupyter pyspark
```

### 2. Environnement Hadoop (optionnel, pour la partie MapReduce)
* **Apache Hadoop** (ex. `3.4.0`) configuré avec **HDFS** et **YARN** (`$HADOOP_HOME` défini dans le `PATH`).

---

## 🚀 Exécution

1. **Lancer Jupyter Notebook :**
   ```bash
   jupyter notebook TP_Comptage_de_mots.ipynb
   ```
2. **Exécuter les sections I à IV** pour générer les jeux de données et mesurer les temps d'exécution de **Python simple** et du **Pseudo-MapReduce** à l'aide de `time.perf_counter()`.
3. **Exécuter la section V** pour lancer le job **Hadoop MapReduce** sur HDFS :
   ```bash
   start-dfs.sh
   start-yarn.sh
   hdfs dfs -mkdir -p /user/$USER/wordcount/input
   hdfs dfs -put mots500.txt /user/$USER/wordcount/input/
   hadoop jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.4.0.jar \
       wordcount /user/$USER/wordcount/input /user/$USER/wordcount/output
   hdfs dfs -cat /user/$USER/wordcount/output/part-r-00000
   ```
4. **Exécuter la cellule PySpark** en adaptant le chemin du fichier (`mots500.txt`, `mots50000000.txt`, etc.).

---

## 📈 Résultats expérimentaux

Temps d'exécution mesurés (en **secondes**) selon la taille du jeu de données :

| Volumétrie (nombre de lignes) | Python simple | Pseudo-MapReduce | Hadoop MapReduce | PySpark |
| :--- | :---: | :---: | :---: | :---: |
| **500** | `0,00072 s` | `0,00110 s` | `6,568 s` | `0,178 s` |
| **2 500** *(25M lignes générées dans le test)* | `9,561 s` | `0,00189 s`* | `12,524 s` | `0,258 s` |
| **25 000 000** | `9,534 s` | `33,202 s` | `51,578 s` | `0,784 s` |
| **50 000 000** | `19,226 s` | `82,758 s` | `86,445 s` | `7,256 s` |

*\*Note méthodologique : dans le notebook d'origine, la cellule de génération de la section II (`mots2500.txt`) génère $25\,000\,000$ lignes au lieu de $2\,500$, tandis que l'exécution Pseudo-MapReduce correspondante portait sur un fichier de $1\,000$ lignes ($200$ occurrences par mot).*

---

## 🔍 Enseignements clés

* **Faibles volumes ($< 10^4$ lignes) :** le **Python séquentiel** est imbattable (`< 1 ms`). Hadoop MapReduce souffre d'un temps de latence (*overhead*) important lié à l'initialisation de la JVM, de HDFS et des conteneurs YARN (`~6,5 s` à vide).
* **Limites du Pseudo-MapReduce :** l'allocation d'une liste intermédiaire géante de tuples `(mot, 1)` et de listes de valeurs en mémoire fait exploser le temps d'exécution (`82,76 s` pour $50\,000\,000$ lignes, soit plus de **4× plus lent** que le dictionnaire Python simple).
* **Passage à l'échelle avec PySpark :** grâce à son moteur d'exécution optimisé en mémoire (Catalyst / Tungsten) et au parallélisme multi-cœurs (`local[*]`), **PySpark** surpasse toutes les autres approches dès les volumes intermédiaires et traite $50\,000\,000$ lignes en **7,26 s** (environ **2,6× plus rapide** que Python simple et **11,9× plus rapide** que Hadoop MapReduce).