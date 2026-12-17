## Practical 8: Evaluation of Classification Models

**Algorithm:**
1. Import the required libraries: NumPy, Pandas, Matplotlib and Scikit-learn.
2. Load the **Breast Cancer dataset** using `load_breast_cancer()`.
3. Separate independent features (X) and target variable (y).
4. Display the number of samples, features and target class distribution.
5. Split the dataset into 80% training data and 20% testing data using `train_test_split()`.
6. Create two classification models:
   • Decision Tree Classifier
   • Gaussian Naive Bayes
7. Train both models using `model.fit()` on the training data.
8. Generate predictions on test data using `model.predict()`.
9. Calculate the Confusion Matrix for the Decision Tree model and visualize it.
10. Calculate Accuracy, Precision, Recall and F1-Score for the Decision Tree.
11. Calculate the Confusion Matrix for Gaussian Naive Bayes and visualize it.
12. Calculate Accuracy, Precision, Recall and F1-Score for Gaussian Naive Bayes.
13. Extract prediction probabilities using `predict_proba()`.
14. Calculate ROC Curve values (FPR and TPR) for both models.
15. Calculate ROC-AUC scores using `roc_auc_score()`.
16. Plot and compare ROC curves of both classification models.
17. Create a comparison table to compare the performance of both models.

**Algorithms Used:**
1. Decision Tree Classifier
2. Gaussian Naive Bayes

**Evaluation Metrics:** Confusion Matrix, Accuracy, Precision, Recall, F1-Score, ROC Curve and ROC-AUC.
