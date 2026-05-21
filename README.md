# Breast Cancer Decision Tree Classification

This project uses a Decision Tree Classifier to predict whether a breast cancer cell sample is **malignant** or **benign** based on features computed from digitized images of fine needle aspirate (FNA) cell samples.

The goal of this project is to demonstrate a complete beginner-friendly machine learning workflow, including data loading, feature/target separation, train-test splitting, model training, prediction, evaluation, and decision tree visualization.

---

## Project Overview

Breast cancer diagnosis datasets are commonly used to understand how machine learning models can support classification problems in healthcare. In this project, the model uses cell nucleus characteristics from FNA images to classify each sample into one of two classes:

- **2 = Malignant**
- **4 = Benign**

A Decision Tree model was selected because it is easy to interpret and provides a clear visual structure of how classification decisions are made.

---

## Dataset Information

The dataset contains numerical features computed from digitized images of breast mass cell samples. These features describe the characteristics of cell nuclei present in the image.

The target variable is:

```text
class
```

The feature variables are all remaining columns in the dataset.

For this project:

```python
y = df["class"]
X = df.drop("class", axis=1)
```

---

## Tools and Technologies Used

- Python
- Jupyter Notebook
- pandas
- NumPy
- scikit-learn
- matplotlib
- seaborn

---

## Project Workflow

The notebook follows these main steps:

1. Load the breast cancer dataset
2. Assign the target variable `y` to the `class` column
3. Assign feature variables `X` to the remaining columns
4. Split the data into:
   - 80% training data
   - 20% testing data
5. Train a Decision Tree Classifier using the training data
6. Predict class labels using the test data
7. Evaluate the model using:
   - Confusion matrix
   - Accuracy score
8. Visualize the trained decision tree

---

## Model Used

The machine learning model used in this project is:

```python
DecisionTreeClassifier
```

Decision trees are useful because they split the dataset based on feature values and create a tree-like structure that can be interpreted visually. Each internal node represents a decision rule, and each leaf node represents a predicted class.

---

## Results

The Decision Tree model achieved an accuracy of:

```text
93.86%
```

The confusion matrix was:

```text
[[68  4]
 [ 3 39]]
```

This means:

- 68 malignant samples were correctly classified
- 39 benign samples were correctly classified
- 4 samples were misclassified as benign
- 3 samples were misclassified as malignant

Overall, the model performed well on the test dataset and showed strong classification accuracy.

---

## Confusion Matrix

![Confusion Matrix](outputs/confusion_matrix.png)

---

## Decision Tree Visualization

![Decision Tree](outputs/decision_tree.png)

---

## Key Takeaways

- The Decision Tree model was able to classify breast cancer samples with high accuracy.
- The confusion matrix helped identify where the model made correct and incorrect predictions.
- Visualizing the decision tree made the model easier to understand and interpret.
- This project demonstrates the full machine learning process from dataset preparation to model evaluation.

---

## Limitations

Although the model achieved high accuracy, there are a few limitations:

- Decision Trees can overfit if not carefully tuned.
- Accuracy alone may not be enough for healthcare-related classification problems.
- Additional evaluation metrics such as precision, recall, F1-score, and ROC-AUC would provide a deeper understanding of model performance.
- In real healthcare applications, machine learning models should support clinical decision-making, not replace medical professionals.

---

## Future Improvements

Possible future improvements include:

- Add precision, recall, and F1-score
- Compare Decision Tree performance with other models such as:
  - Logistic Regression
  - Random Forest
  - Support Vector Machine
- Perform hyperparameter tuning
- Add feature importance analysis
- Improve decision tree pruning to reduce overfitting
- Build a simple Streamlit app for interactive prediction

---

## Project Structure

```text
breast-cancer-decision-tree-classification/
│
├── data/
│   └── breast_cancer_dataset.csv
│
├── notebooks/
│   └── breast_cancer_decision_tree.ipynb
│
├── outputs/
│   ├── confusion_matrix.png
│   └── decision_tree.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## How to Run This Project

1. Clone the repository:

```bash
git clone https://github.com/naringrekarchinmay/breast-cancer-decision-tree-classification.git
```

2. Navigate into the project folder:

```bash
cd breast-cancer-decision-tree-classification
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Open the notebook:

```bash
jupyter notebook notebooks/breast_cancer_decision_tree.ipynb
```

5. Run all cells in the notebook.

---

## Author

**Chinmay Naringrekar**

Data Analyst focused on machine learning, business intelligence, forecasting, and operational analytics.

- GitHub: [naringrekarchinmay](https://github.com/naringrekarchinmay)
- LinkedIn: [Chinmay Naringrekar](https://www.linkedin.com/in/chinmay-naringrekar)
- Portfolio: [Chinmay Portfolio](https://naringrekarchinmay.github.io/chinmay-portfolio/)
