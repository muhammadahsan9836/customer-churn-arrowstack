# Customer Churn Prediction (Telecom)

## 📌 Project Overview
This project is part of the Arrowstack ML Internship (Task 2). The goal is to predict whether a telecom customer will churn (cancel their subscription) based on their account details, enabling the business to offer targeted retention discounts.

## 📊 Dataset
- Source: IBM Telco Customer Churn Dataset
- Size: 7,043 rows, 21 features
- Target: `Churn` (1 = Yes, 0 = No)
- Challenge: Imbalanced dataset (73% No, 27% Yes). Handled using `class_weight='balanced'` and `scale_pos_weight`.

## 🛠️ Methodology
1. Data Cleaning: Handled missing values in `TotalCharges` and dropped `customerID`.
2. Encoding: Applied One-Hot Encoding for categorical variables.
3. Modeling:
   - Random Forest: Accuracy 79%, Churn Recall 65%.
   - XGBoost: Accuracy 78%, Churn Recall 71%.
4. Conclusion: XGBoost is the better model because it prioritizes Recall, capturing 71% of at-risk customers (crucial for business retention).

## 🚀 How to Reproduce
1. Clone repo: `git clone <your-repo-link>`
2. `python -m venv .venv`
3. `.venv\Scripts\activate`
4. `pip install -r requirements.txt`
5. Run `notebooks/01_churn_eda.ipynb`

## 🏆 Results
- Best Model: XGBoost Classifier
- Recall (Churners): 0.71
- Precision (Churners): 0.56