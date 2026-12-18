# Ionosphere Classification Using Machine Learning

**Course:** Artificial Intelligence – Badr University in Assiut  
**Project:** Binary Classification  
**Team Members:** 
- Yousef Mohsen Osman
- Yousef Mohamed Hatem
- Yousef Gamal Fouad
- Yousef Nagaty Saad

---

## 1. Introduction

This project aims to classify radar signals using Machine Learning techniques.

Two classification algorithms were implemented and compared:
- Gaussian Naive Bayes
- Logistic Regression

The main objective is to train both models using the Ionosphere dataset and evaluate their performance using Accuracy and Confusion Matrices.

## 2. Dataset Description and Observations

**Dataset:** Ionosphere Dataset  
**Source:** UCI Machine Learning Repository  
**Number of Samples:** 351  
**Number of Features:** 34  
**Number of Target Classes:** 2 (`g` and `b`)

**Dataset Observations:**
- The dataset contains 351 samples and 35 columns.
- The first 34 columns represent input features.
- The last column represents the target class.
- The target contains two classes: `g` and `b`.
- Class distribution:
  - `g`: 225 samples.
  - `b`: 126 samples.
- No missing values were found.

## 3. Model Building Steps

The following steps were performed:

1. **Loading the Dataset:** The dataset was loaded using Pandas.
2. **Feature and Target Selection:** The first 34 columns were selected as input features (X), while the last column was selected as the target (y).
3. **Train/Test Split:** The dataset was divided into:
   - 80% Training Data.
   - 20% Testing Data.
   - `random_state=42` was used to ensure reproducibility.
4. **Model Training:** Two machine learning models were trained:
   - Gaussian Naive Bayes.
   - Logistic Regression.
5. **Prediction:** Both models were used to predict the target classes of the test data.
6. **Evaluation:** Accuracy and Confusion Matrices were used to evaluate and compare model performance.

## 4. Evaluation Results and Performance Metrics

### Accuracy Results

| Model | Accuracy |
|---|---:|
| Gaussian Naive Bayes | 87.32% |
| Logistic Regression | 83.10% |

### Performance Comparison

- Gaussian Naive Bayes achieved an accuracy of **87.32%**.
- Logistic Regression achieved an accuracy of **83.10%**.
- Gaussian Naive Bayes produced 62 correct predictions out of 71 test samples.
- Logistic Regression produced 59 correct predictions out of 71 test samples.

Gaussian Naive Bayes performed better in this experiment based on the overall accuracy and number of correct predictions.

## 5. Conclusion and Notes

The project demonstrates the use of two supervised machine learning algorithms for binary classification using the Ionosphere dataset.

Based on the experimental results, Gaussian Naive Bayes achieved better accuracy than Logistic Regression.

However, the results are based on a single train/test split, so they do not guarantee that Gaussian Naive Bayes will always perform better.
