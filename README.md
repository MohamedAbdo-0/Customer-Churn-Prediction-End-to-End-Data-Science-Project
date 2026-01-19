
# Customer Churn Prediction

## Project Overview
This project focuses on predicting customer churn using real-world telecom data.
The goal is to identify customers likely to leave the service and support proactive retention strategies.

## Dataset
- Telecom customer behavioral data
- Includes contract type, monthly charges, usage patterns, and service information

## Approach
- Data cleaning and handling missing values
- Encoding categorical variables
- Logistic Regression classification model
- Handling class imbalance using class weighting
- Model evaluation using business-focused metrics

## Key Results
- Reduced missed churn customers from 366 to 171
- Achieved ~79% recall for churn detection
- ROC-AUC score around 0.87

## Business Insights
- Customers with short-term contracts are more likely to churn
- Higher monthly charges significantly increase churn probability

## Visualizations
![Confusion Matrix](images/confusion_matrix.png)
![Churn by Contract](images/churn_by_contract.png)
![Monthly Charges vs Churn](images/monthly_charges_churn.png)

## Tools & Technologies
- Python
- Pandas
- Scikit-learn
- Matplotlib & Seaborn

## Author
Mohamed Abdalmawla
# Customer-Churn-Prediction-End-to-End-Data-Science-Project
