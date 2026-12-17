## Practical 7: Decision Tree Classification using ID3

**Algorithm:**
1. Import the required libraries: Pandas, NumPy, Math, Matplotlib and Scikit-learn.
2. Load the dataset `ID3_Dataset.xlsx` using `pd.read_excel()`.
3. Define an Entropy function to calculate the impurity of the target variable (Play).
4. Calculate the entropy of the entire dataset.
5. Define an Information Gain function to calculate the gain for each attribute.
6. Calculate Information Gain for all attributes: Outlook, Temperature, Humidity and Wind.
7. Select the attribute with the highest Information Gain as the root node.
8. Implement the recursive ID3 algorithm to build the decision tree.
9. Repeat the splitting process using the best remaining attribute until the stopping condition is reached.
10. Display the constructed decision tree.
11. Define a prediction function to predict the class of a new observation.
12. Predict whether to Play or Not Play for a new test observation.
13. Calculate classification accuracy by comparing actual and predicted values.
14. Encode categorical values using `LabelEncoder()`.
15. Implement Scikit-learn's `DecisionTreeClassifier(criterion="entropy")` to verify the ID3 implementation.
16. Visualize the decision tree using `plot_tree()`.

**Algorithm Used:** ID3 (Iterative Dichotomiser 3).

**Important Concepts:**
• Entropy
• Information Gain
• Best Splitting Attribute
• Recursive Tree Construction
• Classification Accuracy

**Note:** The notebook evaluates accuracy on the same dataset used to construct the tree, not on a separate test set.
