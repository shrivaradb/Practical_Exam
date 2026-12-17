## Practical 5: Ridge and Lasso Regularization

**Algorithm:**
1. Import the required libraries: NumPy, Pandas, Matplotlib and Scikit-learn.
2. Create a dataset containing independent variable (X) and dependent variable (Y).
3. Convert the dataset into a Pandas DataFrame.
4. Separate X and Y variables.
5. Visualize the original dataset using a scatter plot.
6. Create a Polynomial Regression model of degree 1 to demonstrate **Underfitting**.
7. Create a Polynomial Regression model of degree 2 to demonstrate a **Good Fit**.
8. Create a Polynomial Regression model of degree 15 with StandardScaler to demonstrate **Overfitting**.
9. Apply **Ridge Regression (L2 Regularization)** using degree 15, StandardScaler and alpha = 10.
10. Apply **Lasso Regression (L1 Regularization)** using degree 15, StandardScaler and alpha = 0.1.
11. Plot and compare all five models to observe the effect of regularization.
12. Evaluate each model using MSE, RMSE and R² Score.
13. Experiment with different Ridge regularization strengths (alpha = 0.01, 0.1, 1, 10, 100).
14. Compare the performance of different alpha values.

**Algorithms / Techniques Used:**
• Polynomial Regression
• Ridge Regression (L2)
• Lasso Regression (L1)
• StandardScaler

**Evaluation Metrics:** MSE, RMSE and R² Score.
