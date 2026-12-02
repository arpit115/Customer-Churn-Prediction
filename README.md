# Customer-Churn-Prediction

# Customer Churn Prediction & Analytics

An end-to-end customer churn analytics and machine learning project using the IBM Telco Customer Churn dataset.

## Live Application
[Launch Customer Churn Prediction App](https://customer-churn-prediction-7edmhsfutsaurfgzpooh4r.streamlit.app/)

## Project Overview
This project analyzes customer behavior, identifies churn patterns, compares machine learning classification models, and predicts whether a telecom customer is likely to leave.

## Business Analysis
- Total customers: 7,043
- Churned customers: 1,869
- Retained customers: 5,174
- Overall churn rate: 26.54%

## Machine Learning Models

Three classification models were trained and evaluated:

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 80.70% | 65.84% | 56.68% | 60.92% | 84.18% |
| Random Forest | 76.58% | 54.25% | 75.13% | 63.00% | 84.26% |
| Decision Tree | 73.81% | 50.41% | 81.82% | 62.39% | 82.56% |

Random Forest achieved the highest F1 score, while Logistic Regression achieved the highest accuracy.

## Power BI Dashboard
The interactive dashboard includes:
- Customer churn KPIs
- Churn analysis by contract and payment method
- Tenure-based churn analysis
- Monthly charges and revenue analysis
- Machine learning model comparison
- Predicted customer churn distributions

## Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib
- Power BI
- SQL
- Streamlit
- GitHub

## Deployment
The prediction application is deployed using Streamlit Community Cloud.

## Dataset
IBM Telco Customer Churn Dataset.

## Author
Arpit Wadhwa
