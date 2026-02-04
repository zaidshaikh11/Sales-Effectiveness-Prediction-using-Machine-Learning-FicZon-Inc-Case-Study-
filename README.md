📊 Sales Effectiveness Prediction – Lead Quality Classification

This project uses machine learning to predict whether a sales lead is High Potential or Low Potential, helping sales teams focus on the most valuable opportunities and improve overall sales effectiveness.

🧠 Problem Statement

FicZon Inc faced declining sales due to manual and subjective lead classification. The goal was to build a data-driven system to automatically predict lead quality using historical sales data.

📂 Dataset

Source: MySQL Database (project_sales → data table)

Records: 7,422

Features: Created, Product_ID, Source, Mobile, EMAIL, Sales_Agent, Location, Delivery_Mode

Target: Status (High / Low Potential)

🔧 Tech Stack

Python

Pandas, NumPy

Seaborn, Matplotlib

Scikit-learn

Imbalanced-learn (SMOTE)

XGBoost

MySQL

🔍 Workflow

Data extraction from MySQL

Data cleaning & preprocessing

Exploratory Data Analysis (EDA)

Encoding categorical variables

Handling class imbalance with SMOTE

Model training (Logistic Regression, Random Forest, XGBoost)

Model evaluation

Saving the best model using joblib

🚀 Model Used

XGBoost Classifier
Chosen for its high accuracy and strong performance on structured data.

📈 Results

The final model effectively classifies leads into High and Low Potential categories, helping optimize sales effort and improve conversion rates.

📦 How to Run
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost joblib

import joblib
model = joblib.load("FicZon_Sales_Lead.pkl")

📌 Future Scope

Deploy as a web/API service

Integrate with CRM tools

Add real-time lead scoring

Include customer engagement features
