# Unsupervised Patient Stratification in Heart Disease

Clustering cardiac patients into clinically meaningful subgroups using K-Means, GMM, and Hierarchical Clustering.

Five-person team project for the **Machine Learning** course, MSc in Health Data Science (URV).

## Overview

Looking for clinically meaningful patient subgroups in a cardiac cohort. The diagnosis was used to select the features and to evaluate the result, but not to form the clusters.

- **Dataset:** Heart Disease dataset (UCI Machine Learning Repository), `processed.cleveland.data`
- **Cohort:** 303 patients, 13 clinical features (age, cholesterol, resting blood pressure, etc.), diagnosis binarized as the ground truth
- **Feature selection:** 4 independent methods compared — ANOVA F-test (k-Best), ReliefF, Wrapper, and Recursive Feature Elimination (RFE) — cross-checked for agreement on the most clinically relevant features
- **Best result:** Hierarchical Clustering (k=2, Ward linkage) came closest to the healthy/disease split, with an Adjusted Rand Index of 0.30 (K-Means 0.25, GMM 0.20). These moderate values show that the subgroups only partly match the diagnosis

## Methodology

1. **Data cleaning** — median imputation for missing values, correct typing of categorical vs. numerical variables
2. **Dimensionality exploration** — PCA for 2D/3D visualization, with cumulative explained variance analysis (no strong elbow — 13 components needed for 85% variance, indicating no low-dimensional structure)
3. **Feature selection** — ANOVA/k-Best, ReliefF, Wrapper, and RFE compared and cross-checked for agreement. These methods use the diagnosis label
4. **K-Means** — model selection via Elbow Method + Silhouette Score (k=4)
5. **Gaussian Mixture Model** — model selection via BIC/AIC (k=7), allowing elliptical, non-spherical clusters
6. **Hierarchical Clustering** — Ward, complete, and average linkage compared via dendrograms; final choice (k=2) validated with silhouette score
7. **Evaluation** — all three methods compared against the diagnosis via Adjusted Rand Index (ARI) and confusion matrices, with per-cluster clinical characterization

## Repository layout

```text
.
├── data/
│   ├── 01_raw/                      # Original UCI dataset
│   ├── 02_cleaned/                  # Imputed and standardized data
│   └── 03_selected/                 # Feature selection outputs and PCA models
│
├── docs/
│   └── report/
│       └── Team11_UnsupervisedLearning_Report.pdf
│
├── Figures/                         # Saved visualizations: boxplots, scatter matrices
│
├── notebooks/
│   ├── 1_DataExploration_StatisticsVisualization.ipynb
│   ├── 2_PCA_FeatureSelection.ipynb
│   ├── 3_kMeans.ipynb
│   ├── 4_GMM.ipynb
│   ├── 5_HierarchicalClustering.ipynb
│   └── Team11_UnsupervisedLearning_Notebook.ipynb   # Final unified, end-to-end notebook
│
├── environment.yml
└── README.md
```

## Tech stack

`Python` · `scikit-learn` (K-Means, GMM, Hierarchical Clustering, PCA, feature selection) · `NumPy` / `pandas` · `matplotlib` / `seaborn`
