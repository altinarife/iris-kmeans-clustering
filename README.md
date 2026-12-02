# Iris K-Means Clustering

Unsupervised learning on the Iris dataset: testing whether the data is clusterable, choosing the number of clusters with four validation metrics, clustering with K-Means, and interpreting the result with PCA, centroid analysis, and cluster profiling.

![K-Means clusters in PCA space](figures/06_pca_clusters.png)

## Key findings

- **The data is clusterable.** The Hopkins statistic averages **0.82** over 50 random seeds (0.5 would mean random data; above 0.7 indicates clear structure).
- **k = 2 is the best choice.** The elbow method, silhouette score, Calinski-Harabasz index, and Davies-Bouldin index all agree. k = 3 is a close second.
- **The clusters are defined by petal size.** Petal length differs by 3.4 cm between cluster centers and petal width by 1.4 cm.
- **The separation is clean.** Average silhouette is **0.581**, and no observation has a negative silhouette value.
- **PCA keeps 95.8% of the variance** in two components, so the 2D plot is a faithful view of the 4D clusters.

| Cluster | Size | sepal_length | sepal_width | petal_length | petal_width | Profile |
|---|---|---|---|---|---|---|
| 0 | 50 | 5.01 | 3.43 | 1.46 | 0.25 | Small petals, tight and uniform group |
| 1 | 99 | 6.27 | 2.87 | 4.90 | 1.67 | Large petals, more variable group |

Model summary: k = 2, inertia (WCSS) = 221.0, 6 iterations (best of 10 initializations).

## Workflow

1. **Exploration:** shape, types, missing values, descriptive statistics, histograms, boxplots, pairplot, correlation matrix
2. **Preprocessing:** 1 duplicate row removed (149 rows remain), IQR outlier check (4 mild `sepal_width` outliers kept), `StandardScaler`
3. **Cluster tendency:** Hopkins statistic, averaged over 50 seeds
4. **Choosing k:** WCSS elbow, silhouette, Calinski-Harabasz, Davies-Bouldin for k = 1 to 10
5. **K-Means:** k-means++ initialization, 10 restarts, fixed random seed
6. **PCA:** 2D projection with centroids and cluster labels annotated
7. **Cluster centers:** converted back to the original scale with `inverse_transform`
8. **Profiling:** mean and standard deviation per cluster, boxplots, radar chart
9. **Diagnostics:** silhouette plot
10. **Reflection:** challenges and next steps (see the report)

## Figures

| | |
|---|---|
| ![Pairplot](figures/01_pairplot.png) | ![Choosing k](figures/04_choose_k.png) |
| ![Cluster boxplots](figures/08_cluster_boxplots.png) | ![Silhouette plot](figures/09_silhouette_plot.png) |

## Project structure

```
iris-kmeans-clustering/
├── iris_unsupervised_capstone.py   # full workflow, commented step by step
├── iris.csv                        # input data (4 numeric features, no species column)
├── iris_with_clusters.csv          # output: data plus predicted cluster labels
├── figures/                        # all generated plots
├── report.pdf                      # written report
├── requirements.txt
└── README.md
```

## How to run

```bash
# 1. Create and activate a virtual environment (optional but recommended)
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the full analysis
python iris_unsupervised_capstone.py
```

The script prints a summary for each step, displays each figure (close the window to continue), and saves every figure to `figures/`. It also writes `iris_with_clusters.csv`.

## Notes and limitations

- The dataset has **no species labels**, so evaluation uses internal metrics only (silhouette, Calinski-Harabasz, Davies-Bouldin) rather than external agreement measures.
- K-Means assumes roughly spherical clusters of similar size. Here the clusters are unequal (50 vs 99), and the larger cluster may contain two overlapping sub-groups, which is why k = 3 is a reasonable alternative.
- The Hopkins statistic samples about 10% of the points, so single runs vary (0.73 to 0.86 over 50 seeds). The mean is reported for that reason.

## Possible next steps

- Hierarchical clustering with a dendrogram to test whether the larger cluster splits naturally
- DBSCAN for density-based structure and outlier detection
- Gaussian Mixture Models for unequal cluster sizes and soft assignments
- Side-by-side comparison of k = 2 and k = 3
- External validation with the Adjusted Rand Index if species labels can be obtained
