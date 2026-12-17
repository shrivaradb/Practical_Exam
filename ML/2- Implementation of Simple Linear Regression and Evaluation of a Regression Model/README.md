## Practical 2: Implementation of Simple Linear Regression and Evaluation of a Regression Model

**Algorithm:**
1. Import the required libraries: Pandas, NumPy, Matplotlib and Scikit-learn.
2. Create a dataset containing **Hours Studied** and **Exam Scores**.
3. Convert the dataset into a Pandas DataFrame.
4. Explore the dataset using `df.info()` and `df.describe()`.
5. Visualize the relationship between hours studied and exam scores using a scatter plot.
6. Separate the independent variable (X = Hours) and dependent variable (Y = Score).
7. Split the dataset into 80% training data and 20% testing data using `train_test_split()`.
8. Create a Simple Linear Regression model using `LinearRegression()`.
9. Train the model using `model.fit()`.
10. Display the learned coefficient (slope) and intercept.
11. Predict exam scores using `model.predict()` on test data.
12. Compare actual and predicted values.
13. Evaluate the model using MAE, MSE, RMSE and R² Score.
14. Plot the final regression line along with the actual data points.

**Algorithm Used:** Simple Linear Regression.

**Evaluation Metrics:** MAE, MSE, RMSE and R² Score.
