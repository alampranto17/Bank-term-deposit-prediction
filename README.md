# 🏦 Bank Term Deposit Prediction with Machine Learning

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)  
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0%2B-orange)](https://scikit-learn.org/)  
[![imbalanced-learn](https://img.shields.io/badge/imbalanced--learn-0.9%2B-green)](https://imbalanced-learn.org/)  
[![License](https://img.shields.io/badge/license-MIT-red)](LICENSE)  
[![GitHub stars](https://img.shields.io/github/stars/yourusername/bank-term-deposit-prediction)](https://github.com/yourusername/bank-term-deposit-prediction/stargazers)  


## 🎯 Project Overview

This machine learning project predicts whether a client will subscribe to a **term deposit** (Yes/No) based on data from direct marketing campaigns (phone calls) of a Portuguese banking institution.

### Key Features
- ✅ Predict customer subscription with **90.7% ROC-AUC score**  
- ✅ Handle imbalanced data using SMOTE technique  
- ✅ Complete preprocessing pipeline  
- ✅ Easy-to-use prediction interface  
- ✅ Production-ready code  

---


## 📊 Dataset

### Source
[UCI Machine Learning Repository - Bank Marketing Dataset](https://archive.ics.uci.edu/ml/datasets/bank+marketing)

### Dataset Overview

| Attribute | Value |
|-----------|-------|
| **Total Samples** | 45,211 customers |
| **Features** | 16 attributes |
| **Target Variable** | Term deposit subscription (Yes/No) |
| **Class Distribution** | 88.3% No / 11.7% Yes |
| **Imbalance Ratio** | 7.5:1 |

### Feature Description

| Feature | Type | Description |
|---------|------|-------------|
| **age** | Numeric | Customer's age |
| **job** | Categorical | Type of job (12 categories) |
| **marital** | Categorical | Marital status |
| **education** | Categorical | Education level |
| **default** | Binary | Has credit in default? |
| **balance** | Numeric | Average yearly balance |
| **housing** | Binary | Has housing loan? |
| **loan** | Binary | Has personal loan? |
| **contact** | Categorical | Contact communication type |
| **day** | Numeric | Last contact day of the month |
| **month** | Categorical | Last contact month of year |
| **duration** | Numeric | Last contact duration (seconds) |
| **campaign** | Numeric | Number of contacts during campaign |
| **pdays** | Numeric | Days since previous contact |
| **previous** | Numeric | Number of contacts before campaign |
| **poutcome** | Categorical | Outcome of previous campaign |

---

## 🔧 Technical Approach

### Technology Stack

```python
# Core Libraries
- Python 3.8+
- pandas (Data manipulation)
- numpy (Numerical operations)

# Machine Learning
- scikit-learn (Modeling & preprocessing)
- imbalanced-learn (SMOTE for imbalance)
- joblib (Model serialization)

# Visualization
- matplotlib
- seaborn
- plotly

# Conclusion

This project demonstrates how machine learning can significantly improve bank marketing campaigns. By combining data preprocessing, handling imbalanced data with SMOTE, and training a Logistic Regression model, the system can accurately predict potential term deposit subscribers.

Key takeaways:

- Proper preprocessing (encoding categorical features and scaling numeric features) ensures robust model performance.

- Handling imbalanced classes with SMOTE improves the model’s ability to correctly predict minority class outcomes.

- Logistic Regression provides interpretable feature weights, allowing insights into which customer attributes most influence subscription likelihood.

- Banks can now target high-potential clients, reduce unnecessary marketing costs, increase ROI, and improve customer satisfaction.

In summary: With a carefully engineered machine learning pipeline, raw campaign data can be transformed into actionable business insights, turning costly marketing campaigns into data-driven, efficient strategies