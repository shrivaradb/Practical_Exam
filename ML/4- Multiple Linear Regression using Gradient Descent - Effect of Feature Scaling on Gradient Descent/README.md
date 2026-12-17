## Practical 4: Multiple Linear Regression using Gradient Descent – Effect of Feature Scaling

**Algorithm:**
1. Import the required libraries: Pandas, NumPy, Matplotlib and Scikit-learn.
2. Load the house price dataset using `pd.read_csv()`.
3. Select independent features (X) and target variable (Y = Price_Lakhs).
4. Explore the feature ranges using `df.describe()`.
5. Split the dataset into 80% training data and 20% testing data using `train_test_split()`.
6. Train a Multiple Linear Regression model on the original (unscaled) data using `LinearRegression()` and `model.fit()`.
7. Predict values and evaluate the unscaled model using MSE, RMSE and R² Score.
8. Apply feature scaling using `StandardScaler()`.
9. Train another Multiple Linear Regression model using the standardized features.
10. Predict values and evaluate the scaled model using MSE, RMSE and R² Score.
11. Compare the coefficients and performance of scaled and unscaled models.
12. Initialize Gradient Descent parameters: weights = 0, bias = 0, learning rate = 0.0000001 and iterations = 1000.
13. Implement Gradient Descent on unscaled features by calculating predictions, errors, cost and updating weights and bias.
14. Apply Standardization to the complete feature dataset.
15. Initialize weights and bias to zero, learning rate = 0.01 and iterations = 1000.
16. Implement Gradient Descent again on scaled features and calculate the final cost.
17. Plot cost vs iterations to compare convergence with and without feature scaling.
18. Experiment with different learning rates (0.001, 0.01 and 0.1) and compare their convergence.

**Algorithms / Techniques Used:**
• Multiple Linear Regression
• Batch Gradient Descent
• Feature Scaling (Standardization)

**Evaluation Metrics:** MSE, RMSE and R² Score.
