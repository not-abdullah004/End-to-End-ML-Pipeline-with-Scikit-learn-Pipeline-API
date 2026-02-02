# Customer Churn Prediction Pipeline
Task 2 Internship: Wrote This ReadMe File With ChatGpt

## Overview
This project implements an **end-to-end machine learning pipeline** to predict customer churn using the [Telco Customer Churn dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).  

The pipeline includes:
- Data preprocessing (missing value imputation, feature scaling, categorical encoding)
- Training and evaluation of **Logistic Regression** and **Random Forest** models
- Hyperparameter tuning using **GridSearchCV**
- Saving the final model as a reusable pipeline with **joblib**  

The project is designed to be **production-ready**, allowing for quick deployment and inference on new data.

---

## Dataset
The dataset contains **21 columns** including customer information, service subscriptions, and churn status:

- **customerID** – Unique ID for each customer  
- **gender**, **SeniorCitizen**, **Partner**, **Dependents** – Demographics  
- **tenure**, **PhoneService**, **InternetService**, etc. – Service usage information  
- **MonthlyCharges**, **TotalCharges** – Billing details  
- **Churn** – Target variable (Yes/No)  

**Note:** The `customerID` column is dropped for modeling.

---

## Project Structure
├── customer_churn_pipeline.pkl # Saved trained model pipeline
├── Telco-Customer-Churn.csv # Dataset
├── churn_prediction.ipynb # Jupyter notebook with full pipeline
├── README.md # This file
---

## Requirements
- Python 3.10+  
- pandas  
- numpy  
- scikit-learn  
- matplotlib  
- seaborn  
- joblib  

Install dependencies with:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn joblib
