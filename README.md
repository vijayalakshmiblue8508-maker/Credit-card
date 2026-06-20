# Credit Card Fraud Detection System

## Overview

The Credit Card Fraud Detection System is a data analysis and machine learning project developed to identify and analyze fraudulent credit card transactions. The project uses transaction data to perform exploratory data analysis, fraud behavior analysis, risk assessment, visualization, and predictive modeling.

## Objectives

* Analyze credit card transaction data.
* Identify patterns associated with fraudulent transactions.
* Compare normal and fraudulent transaction behavior.
* Perform risk-level classification based on transaction amounts.
* Visualize transaction trends and fraud distribution.
* Build a machine learning model for transaction analysis.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly
* Scikit-learn
* Google Colab

## Dataset Features

The dataset contains:

* Transaction Time
* Transaction Amount
* Class (0 = Normal Transaction, 1 = Fraudulent Transaction)
* Additional anonymized transaction features

## Project Workflow

### 1. Data Collection

The credit card transaction dataset is loaded from Google Drive into Google Colab.

### 2. Data Preprocessing

* Checked for missing values
* Removed duplicate records
* Verified data types
* Prepared the dataset for analysis

### 3. Exploratory Data Analysis

* Statistical summary generation
* Average transaction amount calculation
* Fraud vs normal transaction comparison
* Group-based transaction analysis

### 4. Fraud Behavior Analysis

* Separate analysis of fraudulent and non-fraudulent transactions
* Transaction amount comparisons
* Pattern identification

### 5. Data Visualization

The project includes:

* Fraud Distribution Chart
* Transaction Amount Distribution
* Scatter Plot Analysis
* Box Plot Analysis
* Correlation Heatmap
* Interactive Plotly Dashboard

### 6. Risk Analysis

Transactions are categorized into:

* Low Risk
* Medium Risk
* High Risk

Based on transaction amount thresholds.

### 7. Machine Learning Model

A Linear Regression model is implemented to analyze the relationship between transaction time and transaction amount.

### 8. Model Evaluation

Performance metrics used:

* R² Score
* Mean Squared Error (MSE)

### 9. Dashboard Development

Interactive dashboards are created using Plotly for:

* Fraud Distribution Analysis
* Transaction Trend Analysis
* Risk Level Distribution
* Correlation Analysis

## Results

* Fraudulent transactions represent a very small portion of the dataset.
* Transaction amount can provide useful insights for fraud analysis.
* Visualizations help identify unusual transaction patterns.
* Risk categorization assists in monitoring potentially suspicious transactions.
**
**output screenshots

<img width="711" height="415" alt="image" src="https://github.com/user-attachments/assets/fc6faa17-dedb-49fd-83c5-ff0ffad0259b" />

<img width="752" height="466" alt="image" src="https://github.com/user-attachments/assets/79e37397-3732-45e9-8aa2-519f991087c8" />

<img width="746" height="489" alt="image" src="https://github.com/user-attachments/assets/afc0951a-e345-472c-a74a-1d4bd7198dc4" />

<img width="691" height="412" alt="image" src="https://github.com/user-attachments/assets/acf7ce90-aea9-4870-b2ee-bd368589ac4e" />

<img width="774" height="497" alt="image" src="https://github.com/user-attachments/assets/357e9c78-14b0-4b72-a6b3-fe79a22a37a6" />

<img width="770" height="483" alt="image" src="https://github.com/user-attachments/assets/200995dd-3a75-4ad5-af15-d29df7d16602" />

<img width="737" height="460" alt="image" src="https://github.com/user-attachments/assets/b41c8c36-0781-43bb-bd8b-7116b5878b91" />

<img width="730" height="512" alt="image" src="https://github.com/user-attachments/assets/e46f07cb-ab84-4867-94f2-da3a180e184d" />

## Conclusion

This project demonstrates how data analytics and machine learning techniques can be used to study credit card transactions and identify fraudulent behavior. The interactive visualizations and risk analysis provide valuable insights for financial institutions and fraud detection systems.

## Future Enhancements

* Implement advanced classification algorithms.
* Improve fraud prediction accuracy.
* Deploy the model as a web application.
* Integrate real-time transaction monitoring.
* Add automated fraud alert notifications.
