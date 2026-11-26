# Model Card: Customer Churn Prediction

## 1. Model Details
- Developer: Muhammad Ahsan
- Model Type: XGBoost Classifier
- Version: 1.0.0

## 2. Intended Use
- Primary Use: Predicting likelihood of telecom customer churn to trigger retention campaigns.
- Out-of-Scope Use: Do not use for credit scoring or non-telecom industries.

## 3. Metrics
- Recall: 0.71 (We catch 71% of actual churners).
- Precision: 0.56 (56% of predicted churners actually churn).
- F1-Score: 0.63.

## 4. Limitations
- False Positives: The model has a moderate false positive rate. Some loyal customers may receive unnecessary retention offers.
- Data Drift: Telecom pricing and plans change rapidly. The model requires retraining every 6 months.