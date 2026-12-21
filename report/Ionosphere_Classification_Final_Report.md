# Ionosphere Classification

### Final Project Report

*Artificial Intelligence Course Project*

---

## Team Members

| Name | Role |
|---|---|
| **Yousef Mohsen Osman** | GaussianNB and LogisticRegression Model Training |
| **Yousef Mohamed Hatem** | Dataset Exploration |
| **Yousef Gamal Fouad** | Importing and Loading Dataset |
| **Yousef Nagaty Saad** | Selecting Features and Target |
| **Yousef Ahmed Mostafa** | Splitting the Dataset |

## 1. Introduction

The aim of this project is to build and compare two machine learning models that classify radar returns from the ionosphere. The task is a binary classification problem: each radar return is assigned to one of two classes, 'g' (Good) or 'b' (Bad).

The project uses the Ionosphere dataset from the UCI Machine Learning Repository. We trained two classifiers, Gaussian Naive Bayes and Logistic Regression, and evaluated their predictions on a separate test set.

## 2. Dataset Description and Observations

| | |
|---|---|
| **Dataset name:** | Ionosphere Dataset |
| **Source:** | UCI Machine Learning Repository – Ionosphere |
| **Dataset page:** | <https://archive.ics.uci.edu/dataset/52/ionosphere> |
| **Number of samples:** | 351 |
| **Number of input features:** | 34 |
| **Target:** | the last column (Class, column index 34) |
| **Task:** | binary classification |
| **Classes:** | 'g' (Good) and 'b' (Bad) |

The dataset contains radar measurements collected by a system in Goose Bay, Labrador. The 34 input attributes are continuous measurements derived from the received radar signals. They represent two attributes for each of 17 pulse numbers. The class label describes whether the radar return shows evidence of structure in the ionosphere. A 'g' label represents a Good return, while a 'b' label represents a Bad return.

During the initial exploration, the dataset was loaded into a Pandas DataFrame. The DataFrame had 351 rows and 35 columns: 34 features and one target column. The first rows were checked, and the missing-value check showed zero missing values in every column.

## 3. Model Building Steps

1. **Import libraries:** Pandas was used to load and inspect the data. Scikit-learn provided the two classification models, the `train_test_split` function, and the `accuracy_score` metric.
2. **Load the dataset:** The file `ionosphere.data` was read with `pandas.read_csv()`. The parameter `header=None` was used because the file does not contain a header row.
3. **Explore the data:** The first five rows and the dataset shape were displayed. Missing values were checked using `isnull().sum()`. No missing values were found.
4. **Select features and target:** The first 34 columns were assigned to `X` as input features. The last column was assigned to `y` as the target class.
5. **Split the dataset:** The data was split into 80% training data and 20% testing data using `train_test_split()`. The `random_state` was set to 42 so that the same split could be reproduced. This produced 280 training samples and 71 test samples.
6. **Train Gaussian Naive Bayes:** A `GaussianNB` model was created and trained using `X_train` and `y_train`. It then predicted the class labels for `X_test`.
7. **Train Logistic Regression:** A `LogisticRegression` model was created with `solver='liblinear'` and `max_iter=200`. It was trained using the same training set and used to predict the test set.
8. **Evaluate the models:** The predictions were compared with `y_test` using `accuracy_score`. Confusion matrices were also used to examine correct and incorrect predictions for each class.

## 4. Evaluation Results and Performance Metrics

Both models were evaluated on the same 71 test samples. The results are shown below.

| Model | Accuracy | Weighted Precision | Weighted Recall | Weighted F1-score |
|---|:---:|:---:|:---:|:---:|
| **Gaussian Naive Bayes** | 87.32% | 87.74% | 87.32% | 87.05% |
| **Logistic Regression** | 83.10% | 86.79% | 83.10% | 81.83% |

The weighted precision, recall, and F1-score were calculated from the test-set confusion matrices using the class supports. Weighted averages take the number of samples in each class into account.

### Confusion Matrices

The rows represent the actual classes and the columns represent the predicted classes. The class order is [b, g].

**Gaussian Naive Bayes**

| Actual / Predicted | b | g |
|---|:---:|:---:|
| **b** | 21 | 7 |
| **g** | 2 | 41 |

**Logistic Regression**

| Actual / Predicted | b | g |
|---|:---:|:---:|
| **b** | 16 | 12 |
| **g** | 0 | 43 |

### Results Discussion

Gaussian Naive Bayes achieved the higher accuracy, correctly classifying 62 out of 71 test samples. Logistic Regression correctly classified 59 out of 71 samples. For this train-test split, Gaussian Naive Bayes performed better overall.

The confusion matrices also show a difference between the models. Gaussian Naive Bayes correctly identified 21 of the 28 'b' samples and 41 of the 43 'g' samples. Logistic Regression correctly identified all 43 'g' samples, but identified only 16 of the 28 'b' samples. This means Logistic Regression missed more Bad-class samples in this test set.

## 5. Conclusion and Notes

In this project, we used the Ionosphere dataset to build a binary classification system and compared Gaussian Naive Bayes with Logistic Regression. Both models were trained and tested using the same data split. Gaussian Naive Bayes achieved an accuracy of 87.32%, while Logistic Regression achieved 83.10%. Based on these results, Gaussian Naive Bayes was the better-performing model in this experiment.

These results should be interpreted with a few limitations in mind. The dataset is relatively small, and the evaluation used one 80/20 train-test split with a fixed random state. A different split may produce different results. Accuracy alone does not describe every type of classification error, so the confusion matrices and class-based metrics are useful additions. Further testing with stratified cross-validation, and additional model settings, could provide a more reliable comparison.

The project demonstrates the main steps of a supervised machine learning workflow: loading data, exploring it, selecting features and target, splitting the data, training models, making predictions, and evaluating performance.
