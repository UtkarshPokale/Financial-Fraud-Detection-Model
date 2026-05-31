# 💳 Financial Fraud Detection and Risk Assessment System

## 📌 Overview

The Financial Fraud Detection and Risk Assessment System is a Machine Learning-based solution designed to identify fraudulent financial transactions and assess transaction risk levels.

The system uses the PaySim dataset, applies data preprocessing, SMOTE oversampling, and Random Forest Classification to detect fraud patterns. An interactive Streamlit dashboard provides fraud analytics, risk scoring, and transaction monitoring capabilities.

---

## 🚀 Features

* Fraud Detection using Machine Learning
* Fraud Risk Assessment
* Fraud Analytics Dashboard
* Transaction Monitoring
* Feature Importance Analysis
* Fraud Pattern Discovery
* Interactive Streamlit Interface

---

## 🛠 Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Random Forest Classifier
* SMOTE
* Streamlit
* Matplotlib
* Seaborn
* Pickle

---

## 📊 Dataset

Dataset Used: PaySim Financial Transactions Dataset

### Features

* step
* type
* amount
* oldbalanceOrg
* newbalanceOrig
* oldbalanceDest
* newbalanceDest
* isFraud
* isFlaggedFraud

Records Used:

* 100,000 Transactions

Fraud Cases:

* 116 Fraudulent Transactions

---

## 🏗 System Architecture

Transaction Data
↓
Data Cleaning
↓
Fraud Analytics
↓
SMOTE Oversampling
↓
Random Forest Model
↓
Risk Assessment
↓
Streamlit Dashboard

---

## 📈 Machine Learning Pipeline

### Data Preprocessing

* Missing Value Check
* One-Hot Encoding
* Feature Engineering

### Data Balancing

* SMOTE Oversampling

### Model

* Random Forest Classifier

### Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1 Score

---

## 📊 Key Findings

Top Fraud Indicators:

1. Transaction Time (step)
2. Transfer Transactions
3. Sender Account Balance
4. Updated Sender Balance
5. Payment Transactions

---

## 💻 Installation

```bash
pip install pandas numpy scikit-learn imbalanced-learn streamlit matplotlib seaborn
```

---

## ▶️ Run Application

```bash
streamlit run app.py
```

---

## 📸 Dashboard Modules

### Home

* Total Transactions
* Fraud Percentage
* Dataset Overview

### Fraud Analytics

* Fraud Distribution
* Transaction Type Analysis
* Fraud Insights

### Fraud Prediction

* Risk Scoring
* Fraud Risk Assessment

### Model Performance

* Accuracy
* Precision
* Recall
* F1 Score
* Feature Importance

---

## 🎯 Applications

* Banking Systems
* Credit Card Fraud Detection
* Digital Payment Monitoring
* Financial Risk Management

---

## 🔮 Future Enhancements

* XGBoost Implementation
* Real-Time Fraud Detection
* Deep Learning Models
* Cloud Deployment
* Banking API Integration

---
