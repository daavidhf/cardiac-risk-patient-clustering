# Unsupervised Patient Stratification in Heart Disease

Clustering cardiac patients into clinically meaningful subgroups using K-Means, GMM, and Hierarchical Clustering.
> Coursework project — Machine Learning (MHEDAS, URV).

## Overview

Discovering meaningful patient subgroups without using diagnostic labels — mirroring the real-world challenge of identifying patient profiles before a formal diagnosis is available.

- **Dataset:** Heart Disease dataset (UCI Machine Learning Repository), `processed.cleveland.data`
- **Cohort:** 303 patients, 13 clinical features (age, cholesterol, resting blood pressure, etc.), diagnosis binarized as the (held-out) ground truth
- **Feature selection:** 4 independent methods compared — ANOVA F-test (k-Best), ReliefF, Wrapper, and Recursive Feature Elimination (RFE) — cross-checked for agreement on the most clinically relevant features
- **Best result:** Hierarchical Clustering (k=2, Ward linkage) achieved the highest Adjusted Rand Index against true diagnosis, naturally recovering the binary healthy/disease separation without ever being given the label

## Methodology

1. **Data cleaning** — median imputation for missing values, correct typing of categorical vs. numerical variables
2. **Dimensionality exploration** — PCA for 2D/3D visualization, with cumulative explained variance analysis (no strong elbow — ~12 components needed for 85% variance, indicating no low-dimensional structure)
3. **Feature selection** — ANOVA/k-Best, ReliefF, Wrapper, and RFE compared and cross-checked for agreement
4. **K-Means** — model selection via Elbow Method + Silhouette Score (k=4)
5. **Gaussian Mixture Model** — model selection via BIC/AIC (k=7), allowing elliptical, non-spherical clusters
6. **Hierarchical Clustering** — Ward, complete, and average linkage compared via dendrograms; final choice (k=2) validated with silhouette score
7. **Evaluation** — the diagnosis label is revealed only at this final stage; all three methods compared against it via Adjusted Rand Index (ARI) and confusion matrices, with per-cluster clinical characterization

## Repository layout

```text
.
├── data/
│   ├── 01_raw/                      # Original UCI dataset
│   ├── 02_cleaned/                  # Imputed and standardized data
│   └── 03_selected/                 # Feature selection outputs and PCA models
│
├── docs/
│   ├── guide/                       # Assignment instructions
│   └── report/
│       └── Team11_UnsupervisedLearning_Report.pdf
│
├── figures/                         # Saved visualizations: boxplots, scatter matrices
│
├── notebooks/
│   ├── 1_DataExploration_StatisticsVisualization.ipynb
│   ├── 2_PCA_FeatureSelection.ipynb
│   ├── 3_KMeans.ipynb
│   ├── 4_GMM.ipynb
│   ├── 5_HierarchicalClustering.ipynb
│   └── Team11_UnsupervisedLearning_Notebook.ipynb   # Final unified, end-to-end notebook
│
└── README.md
```

## Tech stack

`Python` · `scikit-learn` (K-Means, GMM, Hierarchical Clustering, PCA, feature selection) · `NumPy` / `pandas` · `matplotlib` / `seaborn`
