# Clustering Economies with K-Means

## Objective
I used K-Means clustering to group economies based on development indicators and examined how these groups compare with the World Bank's income classifications.

## Methodology
- Downloaded 10 World Bank development indicators across 209 economies and filled missing values using median imputation.
- Standardized the development indicators to prevent features with larger scales from dominating the clustering.
- Fitted a K-Means model with K = 4 and examined each cluster's economic characteristics.
- Used the elbow method and silhouette analysis to evaluate K values from 2 to 10.
- Applied Principal Component Analysis (PCA) to visualize the clusters in two dimensions.
- Compared cluster assignments with the World Bank's income classifications.
- Wrote a prompt for AI to generate a reusable function that selects K based on silhouette scores and verified its results against my original calculations.

## Key Findings
- With K = 4, the smallest cluster contained 11 economies and the largest contained 94.
- K = 2 produced the highest silhouette score of 0.2729, compared to 0.2065 for K = 4, suggesting that the economies were not strongly separated.
- The first two principal components explained a combined 54.8% of the variance.
- The 94-country middle-income cluster contained 27 high-income economies and 50 upper-middle-income economies.
- Of those 27 high-income economies, 15 had at least one missing value replaced with the median, which may have influenced their cluster assignments.
- My AI-generated function passed every check in the first round with a 0% difference across all silhouette scores. It correctly selected K = 2 when testing K from 2 to 10 and K = 4 when testing K from 3 to 10.

Overall, I found that K-Means can identify meaningful economic patterns, but the results are sensitive to missing data, feature selection and initialization. A higher silhouette score does not necessarily produce more economically interpretable groups.
