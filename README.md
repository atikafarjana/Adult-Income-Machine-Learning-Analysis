# Adult Income Machine Learning Analysis

## Project Overview

This project analyzes the Adult Income Dataset to explore the factors associated with individuals earning more than $50K annually and applies machine learning algorithms for regression and classification tasks.

The project was completed as part of an academic Machine Learning Midterm Assignment.

## Objectives

- Perform Exploratory Data Analysis (EDA).
- Identify the three most important features associated with income.
- Develop preprocessing pipelines for numerical and categorical data.
- Apply Linear Regression and SGD Regressor.
- Build a Logistic Regression classification model.
- Optimize a K-Nearest Neighbors (KNN) model using GridSearchCV.
- Compare model performance using appropriate evaluation metrics.

## Dataset

**Dataset:** Adult Income Dataset

**Observations:** 48,842 (before duplicate removal)

**Features:** Demographic, educational, occupational, and financial attributes.

**Target Variables:**
- Regression: `hours-per-week`
- Classification: `income`

## Methodology

### 1. Exploratory Data Analysis
- Dataset exploration and cleaning.
- Income distribution analysis.
- Feature comparison using visualizations.
- Selection of three important features.

### 2. Data Preprocessing
- Missing-value imputation.
- Median imputation for numerical features.
- Most-frequent imputation for categorical features.
- StandardScaler.
- One-Hot Encoding.
- ColumnTransformer and Pipeline.

### 3. Regression Models
- Linear Regression.
- SGD Regressor.

### 4. Classification Models
- Logistic Regression.
- K-Nearest Neighbors (KNN).

### 5. Hyperparameter Optimization
- GridSearchCV.
- 3-fold cross-validation.
- Parameter tuning for KNN.

## Model Performance

### Regression Results

| Model | R² Score | MAE | MSE |
|---|---:|---:|---:|
| Linear Regression | 0.1783 | 7.7730 | 125.4962 |
| SGD Regressor | 0.1779 | 7.8101 | 125.5498 |

### Classification Results

| Model | Accuracy | Precision | Recall |
|---|---:|---:|---:|
| Logistic Regression | 85.32% | 73.99% | 59.65% |
| Tuned KNN | 83.90% | 68.40% | 60.85% |

**Best Classification Model:** Logistic Regression, based on accuracy and precision.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Google Colab

## Repository Structure

```text
├── notebook/
├── report/
├── images/
└── README.md
```

## Key Findings

- Marital status, education, and occupation were identified as important features associated with income.
- Linear Regression performed slightly better than SGD Regressor.
- Logistic Regression achieved higher accuracy and precision than tuned KNN.
- Tuned KNN achieved slightly higher recall.

## Limitations

- Regression models showed relatively low explanatory power.
- Classification models did not identify all high-income individuals.
- The observed relationships between features and income do not establish causation.

## Author

**Atika Farjana**

B.Sc. (Honours) in Statistics

GitHub: [atikafarjana](https://github.com/atikafarjana)
