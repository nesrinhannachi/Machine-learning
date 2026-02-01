# Machine-learning
# 🚨 Projet : Détection d'attaques réseau avec Machine Learning

## 📝 Description du projet
Ce projet a pour objectif la **détection d’attaques réseau** à partir du dataset **CICIDS2017** en utilisant des techniques d’apprentissage automatique. Il combine l’analyse des données, la sélection de features, l’exploration, ainsi que la mise en place de modèles **supervisés** et **non supervisés** pour identifier le trafic normal et anormal sur un réseau.

Le workflow comprend :
- Compréhension et nettoyage des données
- Sélection des features les plus pertinentes
- Exploration des données (**EDA**)
- Modélisation supervisée : Random Forest, XGBoost, SVM
- Modélisation non supervisée : PCA, K-Means, Isolation Forest
- Comparaison et synthèse des méthodes pour la détection d’anomalies

---
## Dataset
The dataset is too large to host on GitHub.  
You can download it from the official source: [CICIDS2017 dataset](https://www.unb.ca/cic/datasets/ids-2017.html)

Place the CSV files in the `data/` folder before running the notebooks.

## 🧰 Environnement

- **Plateforme** : Google Colab
- **Langage** : Python 3
- **Librairies principales** :
  - pandas, numpy, matplotlib, seaborn
  - scikit-learn (RandomForest, SVM, PCA, IsolationForest, KMeans)
  - xgboost
  - joblib (sauvegarde de modèles)
- **Optimisation RAM** : lecture par chunks et conversion des floats en `float32`

---



