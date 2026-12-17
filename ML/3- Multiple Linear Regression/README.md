## Practical 3: Multiple Linear Regression

**Algorithm:**
1. Import the required libraries: Pandas, NumPy, Matplotlib and Scikit-learn.
2. Load the house price dataset using `pd.read_csv()`.
3. Display the first few records using `df.head()`.
4. Check dataset dimensions, information and missing values using `df.shape`, `df.info()` and `df.isnull().sum()`.
5. Generate the statistical summary using `df.describe()`.
6. Separate independent variables (X): Area, Bedrooms, Bathrooms, Age, Distance to Metro, Parking, Floor and Balconies.
7. Select the dependent variable (Y): House Price.
8. Split the dataset into 80% training and 20% testing sets using `train_test_split()`.
9. Create a Multiple Linear Regression model using `LinearRegression()`.
10. Train the model using `model.fit()`.
11. Display the model's intercept and coefficients.
12. Predict house prices using `model.predict()` on test data.
13. Calculate MAE, MSE, RMSE and R² Score to evaluate the model.
14. Visualize actual vs predicted house prices using a scatter plot.
15. Predict the price of a new house using the trained model.

**Algorithm Used:** Multiple Linear Regression.

**Evaluation Metrics:** MAE, MSE, RMSE and R² Score.
