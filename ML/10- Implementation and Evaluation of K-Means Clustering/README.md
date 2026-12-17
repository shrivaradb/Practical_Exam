## Practical 10: Implementation and Evaluation of K-Means Clustering

**Algorithm:**
1. Import the required libraries: NumPy, Pandas, Matplotlib and Scikit-learn.
2. Generate a synthetic customer dataset using `make_blobs()` with 300 samples and 4 cluster centres.
3. Clip the generated values between 1 and 100.
4. Convert the dataset into a Pandas DataFrame with two features: Annual Income and Spending Score.
5. Save the dataset as `customer_segmentation.csv`.
6. Display dataset shape, first few records and statistical summary.
7. Visualize the raw dataset using a scatter plot.
8. Select Annual Income and Spending Score as input features.
9. Apply **K-Means Clustering** with K = 4 using `KMeans()`.
10. Assign cluster labels using `fit_predict()` and calculate cluster centroids.
11. Display cluster sizes and WCSS (Inertia).
12. Visualize the four clusters along with their centroids.
13. Apply the **Elbow Method** for K values from 2 to 8 and calculate WCSS for each K.
14. Plot the Elbow Curve to identify the optimal number of clusters.
15. Calculate the **Silhouette Score** for each K value from 2 to 8.
16. Plot Silhouette Scores and identify the K with the highest score.
17. Calculate the **Davies-Bouldin Index (DBI)** for each K value.
18. Identify the K value with the lowest DBI.
19. Compare WCSS, Silhouette Score and DBI in a final results table.

**Algorithm Used:** K-Means Clustering.

**Evaluation Techniques:**
• Elbow Method (WCSS)
• Silhouette Score (higher is better)
• Davies-Bouldin Index (lower is better)
