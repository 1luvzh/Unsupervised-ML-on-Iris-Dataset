# Final Project 2 — Unsupervised Learning
## Variant 51 — Iris Flower Species | Module 10

**Objective & research question:** Discover natural groups and unusual observations using iris flower measurements without using known species labels. The observation unit is one flower.

**Data Source & Citation:** Scikit-learn Iris Dataset ([documentation](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html)); [UCI Iris benchmark](https://archive.ics.uci.edu/dataset/53/iris). The real dataset contains 150 observations and four numerical features in centimeters: sepal length, sepal width, petal length and petal width. The original data have no missing values and one repeated feature row, which was retained. No artificial missingness, feature engineering or target labels were used in this project.

**Exploratory Data Analysis:** Histograms indicate distinct concentrations in petal length and width, suggesting a broad grouping structure. Sepal width is concentrated around 3 cm. Boxplots show different feature spreads and potential extremes. The correlation matrix reveals a strong positive relationship between petal length and petal width; this is association, not causation.

**Preprocessing:** StandardScaler converts the four features to approximately zero mean and unit standard deviation, reducing the influence of unequal feature spreads on distance-based algorithms. No imputation was required. For K=3, the raw-space silhouette was 0.5528 and the standardized-space silhouette was 0.4599; ARI between assignments was 0.8036. Silhouettes in different spaces are not directly equivalent measures of biological validity.

**K-Means:** K=2–8 were tested using inertia and silhouette. K=2 was selected because it achieved the highest silhouette (0.5818); the elbow curve illustrates diminishing gains as K increases. The two clusters contained 100 and 50 observations, with mean petal lengths of 4.906 and 1.462 cm, respectively. Five random seeds yielded the same inertia (222.3617), silhouette (0.5818) and partition (ARI=1.0), indicating stability for these settings. Cluster identifiers are arbitrary and do not establish species identities.

**DBSCAN:** With eps=0.8 and min_samples=5, the algorithm found two clusters (49 and 97 observations) and four noise points. Across 18 parameter combinations, noise counts ranged from 1 to 117 and the number of clusters varied. Smaller radii or higher density requirements generally produce more noise. Noise does not necessarily indicate a measurement error.

**Dimensionality Reduction:** PCA retained 72.96% of standardized variance in PC1 and 22.85% in PC2 (95.81% combined). The PC1 loadings emphasize petal dimensions, whereas PC2 is dominated by sepal width. t-SNE was tested with perplexities 10, 25 and 30; UMAP was tested with 15 and 30 neighbors (min_dist = 0.1). Both UMAP views visually separate the two K-Means groups, but their shapes and locations change with the neighborhood setting.

| Projection | Trustworthiness (10 neighbors) |
|---|---:|
| PCA | 0.9780 |
| t-SNE (perplexity 25) | 0.9875 |
| UMAP (15 neighbors) | 0.9754 |
| UMAP (30 neighbors) | 0.9765 |

All four projections preserve local neighborhoods well according to this metric; t-SNE has the highest trustworthiness among these particular settings. PCA is the most directly interpretable because its linear component loadings and explained variance can be examined. Nonlinear layouts do not preserve all original distances, and visual separation of points colored by K-Means labels does not independently validate the clusters or their species identities.

**Isolation Forest:**

| Contamination | Flagged | Overlap with DBSCAN noise | Disagreement |
|---|---:|---:|---:|
| 2% | 3 | 2 | 3 |
| 5% | 8 | 4 | 4 |
| 10% | 15 | 4 | 11 |

At 5%, all four DBSCAN noise points were also flagged by Isolation Forest. The two algorithms use different definitions of unusualness. Before concluding that a flower measurement is erroneous, check its original record and compare against independent or repeated measurements.

**Limitations & Improvements:** The dataset is small. Results depend on scaling, distance assumptions and algorithm parameters. Two-dimensional projections lose information, and anomaly flags do not confirm errors. Future work should validate patterns on independent flower measurements, test robustness through resampling and compare alternative clustering methods.

**Conclusion:** K-Means and DBSCAN suggest a broad small-petal versus larger-petal structure. PCA preserves most standardized variability in two dimensions, while t-SNE and UMAP provide complementary nonlinear visualizations. Isolation Forest identifies observations requiring closer inspection. These are exploratory findings, not independently verified biological species or anomalies.

**Reproducibility:** All numerical findings, including UMAP, are verified against the saved outputs of the completed Colab execution. The recorded versions are scikit-learn 1.6.1, NumPy 2.4.6 and UMAP 0.5.12. The core experiments use random seed 42; K-Means stability was also tested across seeds 0–4. Library versions or settings may affect the results. The code cell regenerates the tables and plots, and the original feature data are preserved.
