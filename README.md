# Task 4 – Logistic Regression

## Objective

Build a Logistic Regression machine learning model to classify breast cancer tumors as Malignant or Benign.

## Dataset

- Dataset: Breast Cancer Wisconsin Dataset
- Total records: 569
- Total features: 30
- Target: Diagnosis (Malignant / Benign)

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Imported required libraries.
2. Loaded and explored the dataset.
3. Separated input features and target variable.
4. Split the data into training and testing sets.
5. Scaled the features using StandardScaler.
6. Trained a Logistic Regression model.
7. Evaluated predictions using accuracy, confusion matrix and classification report.
8. Tested a sample prediction.

## Model Performance

- Accuracy: 98.25%

## Visualizations

- Confusion Matrix: `visualizations/confusion_matrix.png`

## Project Structure

```text
Task-4-Logistic-Regression/
├── dataset/
├── notebooks/
│   └── logistic_regression.ipynb
├── visualizations/
│   └── confusion_matrix.png
├── requirements.txt
├── .gitignore
└── README.md
```

## Conclusion

The Logistic Regression model achieved 98.25% accuracy on the test dataset and successfully classified malignant and benign tumors.

This project demonstrates a basic binary classification workflow using Python and Scikit-learn.
