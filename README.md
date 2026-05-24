# Projet de Fin de Module - Machine Learning Scikit-Learn Pipelines

Ce projet a ete realise dans le cadre du module "Exploration de donnees" a l'Ecole Marocaine des Sciences de l'Ingenieur (EMSI) pour l'annee universitaire 2025-2026.

## Informations Generales

* **Auteur** : Hiba Omri
* **Filiere** : 4eme IADC (Ingenierie Analytique des Donnees et Calcul)
* **Encadrant / Sous la direction de** : Mohamed MESTARI
* **Module** : Exploration de donnees

## Description du Projet

L'objectif de ce projet est de concevoir, d'implementer et d'evaluer de maniere critique des chaines de traitement de donnees (pipelines) completes en utilisant scikit-learn. Il se divise en deux parties principales :

### Partie I : Etude de cas sur donnees tabulaires (Titanic)
Cette partie met en place un pipeline de classification binaire pour predire la survie des passagers du Titanic.
* **Pretraitements** : ColumnTransformer appliquant l'imputation par la mediane et la mise a l'echelle pour le Random Forest, et l'imputation suivie de la discretisation (KBinsDiscretizer) pour la Regression Logistique.
* **Validation** : Division train/test stratifiee et optimisation des hyperparametres via GridSearchCV.
* **Evaluation** : Comparaison des performances a l'aide de courbes ROC, de matrices de confusion et de mesures d'importance des variables par permutation.

### Partie II : Etude de cas sur donnees textuelles (20 Newsgroups)
Cette partie explore la classification multiclasse de documents textuels sur un sous-ensemble de 4 categories du corpus 20 Newsgroups.
* **Representations** : Comparaison de trois pipelines de vectorisation : comptage de mots brut (CountVectorizer), TF-IDF avec prise en compte des bigrammes (TfidfVectorizer), et Hashing Vectorizer.
* **Classification** : Utilisation du classifieur Naive Bayes Multinomial (MultinomialNB).
* **Analyse** : Inspection des mots les plus significatifs par classe, analyse de la matrice de confusion et discussion sur la sparsite (creusite) des matrices de representation textuelle.

## Structure du Depot

* `Projet_ML_Notebook.ipynb` : Jupyter Notebook contenant l'ensemble du code de pretraitement, de modelisation et d'evaluation experimentale.
* `figures/` : Repertoire regroupant les graphiques et visualisations generes lors de l'execution du notebook (matrices de confusion, courbes ROC, importances de variables).
* `.gitignore` : Configuration excluant les caches de developpement et les fichiers de compilation LaTeX.

## Pre-requis et Installation

Pour executer le notebook localement, vous devez disposer d'un environnement Python avec les bibliotheques suivantes installees :

```bash
pip install numpy pandas matplotlib scikit-learn
```

Une fois les dependances installees, lancez Jupyter Notebook et executez les cellules de `Projet_ML_Notebook.ipynb`.
