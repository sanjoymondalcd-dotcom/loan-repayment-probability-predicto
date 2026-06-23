# Loan Repayment Probability Predictor

## Overview

This project uses Machine Learning to predict the probability that a customer will repay a loan based on financial and demographic information.

## Features

* Data preprocessing using Pandas
* Categorical feature encoding with One-Hot Encoding
* Model training using Linear Regression
* Model saving and loading with Joblib
* Prediction on new loan applicant data
* Export prediction results to Excel

## Dataset Features

* Age
* Annual Income (LPA)
* Borrowed Amount (LPA)
* Credit Score
* Loan Tenure (months)
* Employment Status
* Existing Loans
* Marital Status
* Education Level

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Joblib

## Project Workflow

1. Load training data
2. Preprocess categorical variables
3. Train Linear Regression model
4. Save trained model
5. Load test data
6. Generate repayment probability predictions
7. Export results to Excel

## Files

* Loan_Repayment_Training_Data.csv
* Loan_Repayment_Test_Data_NoLabel.csv
* Repayment_Model.pkl
* Loan_Repayment_Model.ipynb

## Author

Sanjoy Mondal
