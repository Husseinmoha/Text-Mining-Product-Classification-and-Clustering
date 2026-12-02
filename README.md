# Text Mining: Product Classification and Clustering

## Project Overview

A Text Mining coursework project at the University of Milano-Bicocca (MSc Data Science), applying supervised and unsupervised machine learning to e-commerce product titles.

## Dataset

The [PriceRunner Aggregate dataset](https://archive.ics.uci.edu/dataset/837/product+classification+and+clustering) contains **35,311 product records across 10 categories**. Product titles are represented using TF-IDF with unigrams and bigrams.

Source: UCI Machine Learning Repository. Dataset license: CC BY 4.0.

## Task 1 – Text Classification

Product categories are predicted using Logistic Regression and Random Forest with a stratified 80/20 train-test split.

| Model | Accuracy | Weighted F1-score |
|---|---:|---:|
| Logistic Regression | 95.46% | 0.95 |
| Random Forest | 95.40% | 0.95 |

### Confusion Matrices

| Logistic Regression | Random Forest |
|:---:|:---:|
| <img src="results/logistic_regression_confusion_matrix.png" width="300"> | <img src="results/random_forest_confusion_matrix.png" width="300"> |

Both models perform well, with most errors occurring between similar appliance categories.

## Task 2 – Text Clustering

K-Means groups product titles using TF-IDF features. Cluster counts from 2 to 20 are evaluated using silhouette scores and inertia. Truncated SVD provides a two-dimensional visualization.

The selected 10-cluster model achieved a silhouette score of **0.0356** (10 initializations), indicating weak cluster separation. The earlier cluster-count experiment achieved 0.0262 at k = 10 using `n_init="auto"`.

### Clustering Visualizations

| Silhouette Score Analysis | Product Title Clusters |
|:---:|:---:|
| <img src="results/silhouette_scores.png" width="300"> | <img src="results/product_title_clusters.png" width="300"> |

## Technologies

Python · Pandas · NumPy · Scikit-learn · Matplotlib · Seaborn · Jupyter

## How to Run

From the repository root:

```bash
pip install -r requirements.txt
jupyter lab
```

Run [text_classification.ipynb](text_classification.ipynb) and [text_clustering.ipynb](text_clustering.ipynb). The dataset is located in `data/pricerunner_aggregate.csv`.

## Project Report

[Read the full project report](Project_Report.pdf) for methodology, evaluation, limitations and future directions.
