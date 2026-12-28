# Unsupervised patient stratification in heart disease

Do cardiac patients fall into natural groups, and do those groups resemble the diagnosis? We tried K-Means, Gaussian mixtures and hierarchical clustering on 303 patients. The short answer is "only partly".

| Method | Clusters | Chosen with | Adjusted Rand Index vs. diagnosis |
|---|---|---|---|
| Hierarchical (Ward linkage) | 2 | dendrograms, silhouette score | **0.30** |
| K-Means | 4 | elbow method, silhouette score | 0.25 |
| Gaussian mixture | 7 | BIC/AIC | 0.20 |

This was a team project (five people) for the **Machine Learning** course of the MSc in Health Data Science at URV.

## Data

`processed.cleveland.data` from the UCI Heart Disease dataset, with 13 clinical features such as age, cholesterol and resting blood pressure. We reduced the diagnosis to healthy/disease and used it to select features and to evaluate the clusters, but not to form them.

## Steps

1. **Cleaning.** Missing values were filled with the median, and categorical and numerical variables were typed correctly.
2. **PCA**, to look at the data in 2D and 3D. There is no clear elbow and it takes 13 components to reach 85% of the variance, so the data have no low-dimensional structure.
3. **Feature selection** with four methods: ANOVA F-test (k-Best), ReliefF, a wrapper and recursive feature elimination (RFE). We kept an eye on which variables they agreed on. All four use the diagnosis label.
4. **Clustering** with the three algorithms. The Gaussian mixture allows elliptical clusters, and for hierarchical clustering we compared Ward, complete and average linkage.
5. **Evaluation** against the diagnosis with the Adjusted Rand Index and confusion matrices, plus a clinical description of each cluster.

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

To see everything in one place, open the `Team11` notebook. We used scikit-learn, pandas, NumPy, matplotlib and seaborn.
