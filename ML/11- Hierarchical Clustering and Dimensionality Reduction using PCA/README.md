## Practical 11: Hierarchical Clustering and Dimensionality Reduction using PCA

**Algorithm:**
1. Import the required libraries: NumPy, Pandas, Matplotlib, SciPy and Scikit-learn.
2. Create a student dataset containing Attendance, Study Hours, Internal Marks and Assignment Score.
3. Convert the dataset into a Pandas DataFrame.
4. Apply feature standardization using `StandardScaler()`.
5. Perform **Single Linkage Hierarchical Clustering** using Euclidean distance.
6. Generate and plot the Single Linkage Dendrogram.
7. Perform **Complete Linkage Hierarchical Clustering** using Euclidean distance.
8. Generate and plot the Complete Linkage Dendrogram.
9. Set the number of clusters (K) to 3.
10. Create an Agglomerative Clustering model using Single Linkage and assign cluster labels.
11. Create another Agglomerative Clustering model using Complete Linkage and assign cluster labels.
12. Add both cluster labels to the original DataFrame.
13. Apply **Principal Component Analysis (PCA)** using `PCA(n_components=2)`.
14. Transform the standardized data into two principal components (PC1 and PC2).
15. Calculate the explained variance ratio and total variance explained.
16. Visualize the Single Linkage and Complete Linkage clusters in 2D PCA space using scatter plots.

**Algorithms / Techniques Used:**
1. Agglomerative Hierarchical Clustering
2. Single Linkage
3. Complete Linkage
4. Principal Component Analysis (PCA)

**Distance Metric:** Euclidean Distance.

**Dimensionality Reduction:** PCA (2 Components).
