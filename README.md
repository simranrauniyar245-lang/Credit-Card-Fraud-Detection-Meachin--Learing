# 💳 Credit Card Transaction & Fraud Pattern Analysis Using Machine Learning

## 📌 Project Overview
This project analyzes credit card transaction patterns and builds a Machine Learning classification system to detect fraudulent transactions in real time. Built as a B.Tech CSE Machine Learning project for **HCL Tech Career Shaper** submission.

## 🎯 Key Objectives & Workflow
1. **Data Cleaning & Deduplication:** Processed 284,807 European cardholder transactions (`creditcard.csv`), verified zero missing values, and removed 1,081 duplicate records.
2. **Exploratory Data Analysis (EDA):** Identified severe class imbalance (**99.83% Genuine** vs. **0.17% Fraud**) and uncovered transaction amount anomalies using `Matplotlib` and `Seaborn`.
3. **Preprocessing & SMOTE Balancing:** Applied `StandardScaler` on `Time` and `Amount` features and used **SMOTE** on the training set to handle class imbalance without data leakage.
4. **Model Training & Evaluation:** Trained and compared **Logistic Regression**, **Decision Tree**, and **Random Forest** classifiers using Accuracy, Precision, Recall, F1-Score, and Confusion Matrices.
5. **Interactive Web Dashboard:** Deployed a live **Gradio** web application for real-time fraud risk scoring and pattern exploration.

## 🏆 Model Performance Comparison (%)
| Model | Accuracy | Precision | Recall | F1 Score |
| :--- | :---: | :---: | :---: | :---: |
| **Logistic Regression** | 97.37% | 5.31% | 87.37% | 10.02% |
| **Decision Tree** | 98.42% | 7.88% | 78.95% | 14.33% |
| **Random Forest (Best)** | **99.90%** | **67.26%** | **80.00%** | **73.08%** |

## 🛠️ Tech Stack
- **Language:** Python 3
- **Data Analysis & Visualization:** Pandas, NumPy, Matplotlib, Seaborn
- **Machine Learning:** Scikit-Learn, Imbalanced-Learn (SMOTE)
- **Interactive UI:** Gradio
- **Environment:** Google Colab
