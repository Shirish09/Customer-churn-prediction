Customer Churn Prediction – End-to-End Data Science Project

This project predicts customer churn for a telecom company using real-world customer demographics, service usage patterns, and account information.
It is designed as a full, end-to-end machine learning workflow, covering everything from data cleaning to business insights.

⭐ Project Overview

Customer churn is one of the biggest challenges for subscription-based businesses.
The goal of this project is to:

Understand why customers churn

Build machine learning models to predict churn early

Generate actionable recommendations to reduce churn

I evaluated multiple models, interpreted the results, and built the final churn prediction system using Logistic Regression due to its strong and stable performance.

🧹 Steps Performed
1. Data Cleaning & Preprocessing

Handled missing values

Converted incorrect data types

Encoded categorical variables

Scaled numerical features

Dealt with class imbalance using class_weight='balanced'

2. Exploratory Data Analysis (EDA)

Churn distribution analysis

Contract type vs churn

Tenure patterns

Service usage trends

Payment method behaviours

Correlation analysis

3. Modeling

Models trained and compared:

Logistic Regression

Random Forest

XGBoost

4. Model Selection

Logistic Regression was chosen because it delivered:

Recall (Churn): 0.76

ROC-AUC: 0.75

Strong interpretability

Better handling of imbalance

More stable and business-friendly performance

🔍 Feature Importance (Key Drivers of Churn)

Top factors increasing churn:

Fiber optic internet

Electronic check payments

Streaming add-ons

Paperless billing

Multiple lines

Top factors reducing churn:

Long-term contracts (1–2 years)

High tenure

Tech support and online security add-ons

Phone service

Dependents (family accounts)

💡 Business Insights

Based on model interpretation:

Customers on month-to-month contracts churn the most → promote yearly plans

Fiber customers churn heavily → improve reliability or offer better pricing

Switching from Electronic Check → AutoPay reduces churn

Offering security or tech support add-on bundles decreases churn

Long-tenure customers are loyal → build a loyalty program to reward them

🎯 Project Outcome

This project successfully builds a churn prediction model that helps the company:

Detect high-risk customers early

Understand what factors drive churn

Create targeted retention strategies

Improve customer lifetime value

The final model balances accuracy with interpretability, making it useful for analysts and business teams.

🧰 Tech Stack

Python

Pandas

NumPy

Scikit-Learn

XGBoost

Matplotlib & Seaborn

📄 Files in This Repository
File	Description
churn_project.ipynb	Full notebook with EDA, modeling, and insights
requirements.txt	Project dependencies
README.md	Project documentation
🤝 Contributions

Feedback, suggestions, and improvements are always welcome!

🙌 Acknowledgements

Dataset used: Telco Customer Churn (Kaggle / IBM Sample Data).
A big thank you to the open-source community for the tools that made this project possible.