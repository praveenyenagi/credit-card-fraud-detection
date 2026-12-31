# credit-card-fraud-detection
Credit card fraud detection using Python, feature engineering and Logistic Regression.

# Credit Card Fraud Detection Using Machine Learning

## Project Overview
This project aims to identify fraudulent credit card transactions using Python and Logistic Regression.

## Objectives
- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess transaction data.
- Perform feature engineering.
- Build a binary classification model using Logistic Regression.
- Evaluate model performance using classification metrics.

## Dataset
Source: [Kaggle – Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

The dataset contains anonymized credit card transactions with a highly imbalanced fraud distribution.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Model
Logistic Regression with balanced class weights.

## Initial Model Results

| Metric | Result |
|---|---:|
| Accuracy | 97.47% |
| Fraud Precision | 5.52% |
| Fraud Recall | 87.37% |
| Fraud F1-score | 10.38% |

## Key Findings
The initial model detected 83 out of 95 fraudulent transactions in the test set, but generated a high number of false positives.

Further work is planned to improve precision while maintaining good fraud detection recall.

## Project Status
Initial model developed and evaluated. Threshold optimization and improved feature engineering are ongoing.

