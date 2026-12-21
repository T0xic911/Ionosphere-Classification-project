# Ionosphere Signal Classification

AI Course Project – Badr University in Assiut.

A Machine Learning project that classifies radar signals from the ionosphere into two categories: **Good** and **Bad**, using Logistic Regression and Gaussian Naive Bayes.

## Team

| Name | Role |
|------|------|
| Yousef Mohsen Osman | GaussianNB and LogisticRegression Model Training|
| Yousef Mohamed Hatem | Dataset Exploration|
| Yousef Gamal Fouad | Importing And Loading Dataset|
| Yousef Nagaty Saad | Selecting Features and Target|
| Yousef Ahmed Mostafa | Splitting the Dataset|

## Dataset

- **Name:** Ionosphere Dataset
- **Source:** [UCI Machine Learning Repository – Ionosphere](https://archive.ics.uci.edu/dataset/52/ionosphere)
- **Number of Samples:** 351
- **Number of Features:** 34
- **Target Column:** Column 34 (Class)
- **Classification Type:** Binary Classification
- **Classes:** `g` (Good) and `b` (Bad)

The dataset contains radar signal measurements used to classify ionospheric signals into two categories.

The dataset is provided in the `ionosphere.data` file.

## Project Structure

```text
ionosphere-classification-project/
│
├── data/
│   ├── ionosphere.data
│   └── ionosphere.names
│
├── notebooks/
│   └── ionosphere_classification.ipynb
│
├── report/
│   └── final_report.md
│
├── results/
│   └── metrics/
│
├── requirements.txt
│
└── README.md
```

## Machine Learning Models

The project uses two classification algorithms:

1. **Logistic Regression**
2. **Gaussian Naive Bayes**

## Project Workflow

1. Load the dataset using Pandas.
2. Explore and understand the dataset.
3. Check for missing values.
4. Separate input features (X) and target labels (y).
5. Split the dataset into training and testing sets.
6. Train the classification models.
7. Make predictions using the trained models.
8. Evaluate and compare model performance.

## Evaluation

The models will be evaluated using:

- Accuracy Score
- Confusion Matrix

The results of both models will be compared to identify their classification performance.

## Report

The final report will include:

- Introduction
- Dataset Description and Observations
- Model Building Steps
- Evaluation Results
- Conclusion
