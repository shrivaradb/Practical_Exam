## Practical 6: Implementation of Classification Algorithms

**Algorithm:**
1. Import the required libraries: Pandas, NumPy, Matplotlib and Scikit-learn.
2. Load the **Pima Indians Diabetes dataset** using `pd.read_csv()`.
3. Assign column names to the dataset.
4. Check dataset dimensions, data types and statistical summary using `shape`, `dtypes` and `describe()`.
5. Identify and remove duplicate records using `duplicated()` and `drop_duplicates()`.
6. Identify invalid zero values in Glucose, BloodPressure, SkinThickness, Insulin and BMI.
7. Replace invalid zero values with `NaN`.
8. Calculate missing value percentages for each column.
9. Handle missing values using **Median Imputation**.
10. Visualize outliers using boxplots.
11. Separate independent features (X) and target variable (y = Outcome).
12. Split the dataset into 80% training and 20% testing data using stratified `train_test_split()`.
13. Apply feature scaling using `StandardScaler()` (fit on training data and transform both datasets).
14. Train and predict using **Logistic Regression** and calculate accuracy.
15. Train and predict using **K-Nearest Neighbours (KNN)** with k = 5 and calculate accuracy.
16. Train and predict using **Gaussian Naive Bayes** and calculate accuracy.
17. Compare the accuracy of all three classification algorithms using a DataFrame.

**Algorithms Used:**
1. Logistic Regression
2. K-Nearest Neighbours (KNN)
3. Gaussian Naive Bayes

**Evaluation Metric:** Accuracy Score.
