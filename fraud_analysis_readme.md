# 🕵️‍♂️ Fraud Analytics – Credit Card Fraud Detection

## 📌 Overview
This project demonstrates a **Fraud Analytics pipeline** for detecting anomalous credit card transactions.  
The dataset is **highly imbalanced** (fraud cases ~0.17%), making it a challenging real-world problem.  

The solution combines:
- **Exploratory Data Analysis (EDA)**
- **Machine Learning models** (Logistic Regression, Random Forest)
- **SMOTE oversampling** to handle class imbalance
- **SQL-style business rules** for fraud detection
- Export of **suspicious transactions** for review

---

## 🎯 Objectives
- Detect fraudulent transactions with high recall (minimize missed fraud cases).
- Compare baseline and advanced ML models.
- Apply anomaly detection logic via SQL-style queries.
- Provide a reproducible pipeline for fraud detection tasks.

---

## 📂 Dataset
- **Source**: [Kaggle – Credit Card Fraud Detection](https://www.kaggle.com/mlg-ulb/creditcardfraud)  
- **Size**: 284,807 transactions, 30 features  
- **Label**: `Class` → `0 = Legit`, `1 = Fraud`  

---

## 🛠️ Tools & Libraries
- **Python**: Pandas, NumPy, Matplotlib, Scikit-learn, Imbalanced-learn
- **ML Models**: Logistic Regression, Random Forest
- **Oversampling**: SMOTE
- **Artifacts**: Joblib for saving models
- **Optional**: Power BI/Tableau for fraud dashboards

---

## 📊 Workflow
1. **Data Preprocessing**  
   - Scale `Time` & `Amount` features  
   - Train-test split  
   - Handle imbalance with **SMOTE**

2. **EDA (Exploratory Data Analysis)**  
   - Fraud ratio check  
   - Amount distribution (fraud vs legit)  
   - Correlation heatmap  

3. **Modeling**  
   - Logistic Regression (baseline)  
   - Random Forest (improved recall & AUC)  
   - Evaluate with **ROC-AUC, Precision, Recall, F1**  

4. **Threshold Optimization**  
   - Selected threshold to maximize recall (>90%)  

5. **Outputs**  
   - Suspicious transactions CSV  
   - Trained fraud detection model (`.joblib`)  

6. **SQL-Style Business Rules**  
   ```sql
   -- High-value transactions
   SELECT * FROM transactions WHERE amount > 50000;

   -- Too many transactions in <1 min
   SELECT card_id, COUNT(*) 
   FROM transactions
   GROUP BY card_id, DATE(txn_time), HOUR(txn_time), MINUTE(txn_time)
   HAVING COUNT(*) > 3;
