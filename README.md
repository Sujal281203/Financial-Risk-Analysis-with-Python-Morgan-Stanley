# 💰 Financial Risk Analysis with Python — Morgan Stanley

## 📌 Project Overview

This project focuses on analyzing Morgan Stanley customer financial transaction data using Python to understand customer financial behavior, account performance, transaction trends, and financial risk indicators.

The objective is to clean and consolidate customer account data, uncover transaction insights, identify potentially risky or inconsistent financial activity, and provide data-driven recommendations for customer engagement and financial risk monitoring.

---

## 🎯 Project Objectives

The project aims to answer key business questions:

- How do customers interact with different account types?
- What are the trends in debit vs. credit transactions?
- Which accounts show unusually high risk or inconsistent financial activity?
- What transaction behaviors are associated with lower account balances?
- Which accounts may be associated with overdraft incidents?

---

## 📂 Dataset

### Morgan Stanley Financial Transactional Data

The dataset contains transactional information related to customer accounts, including:

- Account Number
- Transaction Date
- Transaction Type
- Transaction Amount
- Account Type
- Available Balance

Transaction types include:

- Credit
- Debit

---

## 🧹 Task 1: Data Cleaning & Formatting

The financial transaction data was cleaned and prepared using Python.

The cleaning process includes:

- Treating special characters and non-numeric entries in financial fields.
- Converting currency amounts into numerical format.
- Validating and formatting date columns.
- Standardizing account types.
- Standardizing transaction categories.

---

## 📊 Task 2: Descriptive Transactional Analysis

The project analyzes transaction activity across different time periods.

### Analysis includes:

- Monthly total credits.
- Monthly total debits.
- Monthly net transaction volume.
- Yearly total credits.
- Yearly total debits.
- Yearly net transaction volume.
- Credit vs. debit trends over time.
- Top-performing accounts based on net inflow.
- Bottom-performing accounts based on net inflow.

### Dormant / Inactive Accounts

Accounts are identified as dormant or inactive when there is a gap of **two months or more between consecutive transactions**.

---

## 👥 Task 3: Customer Profile Building

Customer accounts are grouped according to their transaction activity.

### Activity Levels

Accounts are classified into:

- High Activity
- Medium Activity
- Low Activity

The classification is based on transaction frequency and the project's analysis criteria.

### Customer Segmentation

Customers are segmented based on:

- Average account balance
- Transaction volume
- Transaction frequency

### Customer Profiles

The analysis creates profiles for:

- High-net inflow accounts
- High-frequency, low-balance accounts
- Accounts with negative or near-zero balances

---

## ⚠️ Task 4: Financial Risk Identification

The project identifies potential financial risk indicators from transaction and balance behavior.

The analysis includes:

- Frequent large withdrawals.
- Overdraft activity.
- Balance volatility.
- Irregular transaction behavior.
- Potentially suspicious financial activity.

### Risk Detection Techniques

The project uses statistical techniques such as:

- Standard Deviation
- Coefficient of Variation
- IQR (Interquartile Range)
- Z-Score

These techniques help identify accounts with unusual transaction or balance patterns.

---

## 📈 Task 5: Exploratory Data Analysis & Visualization

Python is used to perform exploratory data analysis and create visualizations.

The visual analysis focuses on:

- Credit and debit trends.
- Transaction patterns.
- Account activity.
- Customer segments.
- Balance behavior.
- Financial risk indicators.
- Anomalous transaction behavior.

---

## 🧪 Task 6: Hypothesis Testing

The project performs hypothesis testing based on customer transaction segmentation.

### Research Question

**Do high-volume transaction accounts have statistically higher average balances than low-volume transaction accounts?**

The analysis compares average balances between high-volume and low-volume transaction accounts and determines whether the difference is statistically significant.

---

## 🎥 Task 7: Video Presentation

A short presentation summarizes the project's:

- Key findings
- Customer transaction behavior
- Financial risk indicators
- Data-backed recommendations

Charts from the analysis are used as visual aids.

---

## 💡 Key Business Insights

The analysis is designed to identify:

- Customer transaction behavior.
- Credit and debit trends.
- High-net inflow accounts.
- High-frequency, low-balance accounts.
- Dormant or inactive accounts.
- Accounts with negative or near-zero balances.
- Potential financial risk patterns.
- Balance volatility.
- Irregular transaction behavior.
- Relationship between transaction activity and account balances.

---

## 🎯 Recommendations

Based on the analysis, potential recommendations include:

- Monitor accounts with frequent large withdrawals.
- Monitor accounts with overdraft activity.
- Review accounts with unusual transaction patterns.
- Develop strategies for different customer activity segments.
- Monitor high-frequency, low-balance accounts.
- Use statistical anomaly detection for risk monitoring.
- Consider re-engagement strategies for dormant accounts.
- Use customer transaction behavior to support financial risk monitoring and customer engagement.

---

## 🛠️ Tools & Technologies

### Programming Language

- Python

### Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

### Skills

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis
- Data Visualization
- Customer Segmentation
- Financial Risk Analysis
- Statistical Analysis
- Hypothesis Testing
- Anomaly Detection
- Business Insights

---

## 🔄 Project Workflow

```text
Morgan Stanley Financial Transaction Data
                 ↓
       Data Cleaning & Formatting
                 ↓
        Data Transformation
                 ↓
   Descriptive Transaction Analysis
                 ↓
        Customer Segmentation
                 ↓
     Financial Risk Identification
                 ↓
      Exploratory Data Analysis
                 ↓
        Data Visualization
                 ↓
       Hypothesis Testing
                 ↓
          Business Insights
                 ↓
          Recommendations
