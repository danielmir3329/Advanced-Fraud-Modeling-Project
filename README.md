# Advanced Fraud Modeling

## Project Overview

This project develops an advanced fraud detection framework using machine learning techniques to identify high-risk transactions and anomalous behavioral patterns.

The objective is to design, engineer, and evaluate multiple fraud detection models while ensuring proper preprocessing, feature engineering, and validation to prevent data leakage and improve model robustness.

---

## Business Problem

Fraudulent transactions lead to financial loss, operational inefficiencies, and reputational damage. Traditional rule-based systems often struggle to adapt to evolving fraud behavior.

This project aims to:

- Detect fraudulent transactions with high recall
- Minimize false positives
- Identify abnormal behavioral patterns
- Provide interpretable risk insights

---

## Dataset Description

The dataset contains transactional and customer-level information, including:

- `Date`
- `Cust_ID`
- `Transaction`
- `Type`
- `Reward_R`
- `Reward_A`
- `Cov_Limit`
- `Income`
- `Fraud_Label` (Target Variable)

The dataset includes both numerical and categorical variables, missing values, and class imbalance typical of fraud problems.

---

## Project Structure

Advanced-Fraud-Modeling/
│
├── data/
├── notebooks/
│   └── Advanced_Fraud_Modeling_Project.ipynb
├── models/
├── outputs/
├── README.md
└── requirements.txt

---

## Methodology

### 1. Data Cleaning
- Handling missing values
- Data type conversions
- Duplicate removal
- Outlier detection

### 2. Exploratory Data Analysis (EDA)
- Class imbalance analysis
- Fraud vs non-fraud distribution
- Correlation matrix (numerical variables)
- Chi-square tests (categorical variables)
- Behavioral pattern visualization

### 3. Feature Engineering
- Transaction frequency per customer
- Rolling transaction counts
- Reward-to-income ratio
- Coverage-to-income ratio
- Exposure metrics
- Time-based behavioral features
- Aggregated customer-level risk metrics

### 4. Data Preprocessing
- Train-test split
- Scaling using training statistics only
- Encoding categorical variables
- Class imbalance handling (SMOTE or class weighting)

### 5. Modeling Techniques

Supervised Models:
- Logistic Regression
- Random Forest
- Gradient Boosting (XGBoost / LightGBM)

Unsupervised Models:
- Isolation Forest
- K-Means Clustering for fraud segmentation

### 6. Model Evaluation

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- Feature Importance Analysis

Special emphasis is placed on **Recall**, as missing fraudulent transactions is more costly than false positives.

---

## Key Machine Learning Concepts Applied

- Supervised Learning
- Unsupervised Anomaly Detection
- Feature Engineering for Fraud Risk
- Correlation vs Categorical Association Testing
- Data Leakage Prevention
- Class Imbalance Mitigation
- Model Interpretability

---

## Results

The final selected model achieved:

- Strong fraud recall performance
- Controlled false positive rate
- Improved detection compared to baseline models

Detailed metrics and model comparison results are available in the project notebook.

---

## Tools and Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn

---

## Future Improvements

- Real-time fraud scoring API
- Model deployment with FastAPI
- SHAP explainability integration
- Drift detection monitoring
- Ensemble model stacking
- Automated retraining pipeline

---

## How to Run the Project

1. Clone the repository:
