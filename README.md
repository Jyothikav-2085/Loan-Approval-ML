# Loan Approval Prediction using Machine Learning

## Problem Statement
The objective of this project is to build a machine learning model that predicts loan approval outcomes based on applicant demographic and financial information, and to derive meaningful business insights that support data-driven decision making.

## Dataset
The dataset contains applicant information such as gender, income, education, credit history, and loan details. It reflects real-world challenges including missing values and mixed data types.

## Approach
- Performed data cleaning and handled missing values using appropriate statistical methods.
- Conducted exploratory data analysis to identify key factors influencing loan approval.
- Encoded categorical variables and scaled numerical features.
- Built and evaluated a Logistic Regression classification model.

## Model Performance
## Model Comparison
Two models were developed and compared:
- Logistic Regression (baseline model)
- Random Forest Classifier

The Random Forest model demonstrated improved performance by capturing non-linear relationships and provided feature importance analysis for better interpretability.


## Key Business Insights
- Applicants with a positive credit history have a significantly higher probability of loan approval.
- Income alone is not a decisive factor for loan approval.
- Loan approval decisions are influenced by multiple risk-based attributes.

## Feature Importance Analysis
The Random Forest model highlights the most influential factors affecting loan approval decisions.

![Feature Importance](feature_importance.png)


## Future Improvements
- Experiment with advanced models such as Random Forest or XGBoost.
- Perform hyperparameter tuning.
- Deploy the model as a web application.
