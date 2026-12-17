## Practical 9: Support Vector Machine (SVM) for Classification

**Algorithm:**
1. Import the required libraries: NumPy, Matplotlib and Scikit-learn.
2. Generate a **linear classification dataset** using `make_classification()` with 300 samples and 2 features.
3. Split the dataset into 75% training data and 25% testing data using `train_test_split()`.
4. Apply feature scaling using `StandardScaler()`.
5. Create a Linear SVM model using `SVC(kernel="linear", C=1.0)`.
6. Train the model using `model.fit()`.
7. Predict the output using `model.predict()`.
8. Evaluate the model using Accuracy Score and Classification Report.
9. Plot the Linear SVM decision boundary.
10. Generate a **non-linear dataset** using `make_moons()` with 300 samples and noise = 0.20.
11. Split the dataset into 75% training data and 25% testing data.
12. Apply feature scaling using `StandardScaler()`.
13. Create an RBF SVM model using `SVC(kernel="rbf", C=1.0, gamma="scale")`.
14. Train the model and predict the output.
15. Evaluate the model using Accuracy Score and Classification Report.
16. Plot the RBF decision boundary.
17. Compare the accuracy of Linear SVM and RBF SVM.

**Algorithms Used:**
1. Linear SVM – For linearly separable data.
2. RBF Kernel SVM – For non-linearly separable data.

**Evaluation Metrics:** Accuracy Score, Precision, Recall and F1-Score.
