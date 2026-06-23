# Customer Churn Analytics & Machine Learning Project

## Overview

This project analyzes customer churn behavior in a telecommunications company using Python, Machine Learning, and Power BI. The objective was to identify key factors contributing to customer churn, develop predictive models, and provide actionable business recommendations to improve customer retention.

---

## Business Problem

Customer churn directly impacts revenue and profitability. Understanding why customers leave allows organizations to proactively implement retention strategies and reduce customer attrition.

---

## Dataset

* Dataset: Telco Customer Churn Dataset
* Records: 7,043 Customers
* Features: 21 Original Variables
* Target Variable: Churn (Yes/No)

---

## Tools & Technologies

### Programming & Analytics

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn

### Business Intelligence

* Power BI

### Version Control

* Git
* GitHub

---

## Project Workflow

### 1. Data Cleaning

* Identified data quality issues in TotalCharges
* Converted data types
* Handled missing values
* Removed duplicates
* Validated dataset consistency

### 2. Exploratory Data Analysis (EDA)

Analyzed:

* Contract Type vs Churn
* Internet Service vs Churn
* Monthly Charges vs Churn
* Tenure vs Churn

### 3. Correlation Analysis

Identified key variables influencing churn behavior.

### 4. Feature Engineering

* One-hot encoding
* Train-test split
* Model-ready dataset creation

### 5. Machine Learning Models

#### Logistic Regression

* Accuracy: 81.83%
* Precision: 68.34%
* Recall: 58.45%
* F1 Score: 63.01%

#### Random Forest

* Accuracy: 79.35%
* Precision: 65.65%
* Recall: 46.11%
* F1 Score: 54.17%

### Best Model

Logistic Regression outperformed Random Forest across all evaluation metrics.

---

## Key Findings

### Major Churn Drivers

* Contract Type
* Customer Tenure
* Monthly Charges
* Internet Service Type
* Payment Method
* Online Security
* Technical Support

### High-Risk Customer Profile

* Month-to-month contract
* Fiber Optic internet service
* Electronic Check payment method
* Higher monthly charges
* Lower customer tenure
* No online security services

---

## Feature Importance

Top features influencing churn:

1. TotalCharges
2. Tenure
3. MonthlyCharges
4. PaymentMethod_Electronic Check
5. InternetService_Fiber Optic
6. Contract_Two Year
7. OnlineSecurity
8. PaperlessBilling
9. Partner Status

---

## Power BI Dashboard

Dashboard Pages:

### Executive Summary

* Total Customers
* Churn Rate
* Churn Distribution
* Contract Analysis

### Churn Drivers

* Internet Service Analysis
* Payment Method Analysis
* Monthly Charges Analysis
* Tenure Analysis

### Customer Segmentation

* Senior Citizen Analysis
* Partner Analysis
* Dependents Analysis

### Executive Recommendations

* Retention Strategies
* High-Risk Customer Profiles
* Business Recommendations

---

## Business Recommendations

1. Encourage migration to annual contracts.
2. Improve onboarding for new customers.
3. Introduce loyalty and retention incentives.
4. Review Fiber Optic pricing and service quality.
5. Bundle Online Security and Technical Support services.

---

## Results

This project successfully identified key churn drivers and developed predictive models capable of supporting customer retention initiatives. The combination of analytics, machine learning, and dashboarding provides a comprehensive solution for churn analysis and decision-making.

## Dashboard Screenshots

### Executive Summary

![Executive Summary](screenshots/executive_summary.png)

### Churn Drivers

![Churn Drivers](screenshots/churn_drivers.png)

### Customer Segmentation

![Customer Segmentation](screenshots/customer_segmentation.png)

### Executive Recommendations

![Executive Recommendations](screenshots/recommendations.png)
