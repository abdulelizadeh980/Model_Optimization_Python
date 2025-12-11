# 🏢 Taiwanese Bankruptcy Prediction  
**Bagging & Boosting Machine Learning Models**

![Accuracy Comparison](PNG1.png)
---------------------------------------------------------------
![Confusion Matrix](PNG2.png)
---------------------------------------------------------------
![Confusion Matrix](PNG3.png)
---------------------------------------------------------------

**Disclaimer:**  
The data were collected from the *Taiwan Economic Journal* for the years **1999–2009**.  
Company bankruptcy was defined based on the official business regulations of the **Taiwan Stock Exchange**.

This dataset is used to predict whether a company is at risk of **bankruptcy**, based on 95 financial indicators.  
The goal is to build **Bagging** and **Boosting** classification models and compare their performance.

---

## 📌 Project Overview

This project solves a **binary classification problem** — predicting bankruptcy risk (Y = 0 or 1).  
It uses ensemble learning techniques:

### ✔ Bagging Classifier  
### ✔ Boosting Classifiers (AdaBoost, Gradient Boosting, XGBoost if used)

A complete ML pipeline is implemented including preprocessing, train-test splitting, model building, tuning, and accuracy evaluation.

---

## 📊 Dataset Description

The dataset contains **96 columns**:

- **Y** → Target class (1 = Bankruptcy, 0 = No Bankruptcy)
- **X1** → Cost of Interest-bearing Debt  
- **X2** → Cash Reinvestment Ratio  
- **X3** → Current Ratio  
- **X4** → Acid Test  
- **X5** → Interest Expenses / Total Revenue  
- **X6** → Total Liability / Equity Ratio  
- **X7** → Liability / Total Assets  
- **X8** → Interest-bearing Debt / Equity  
- **X9** → Contingent Liability / Equity  
- **X10** → Operating Income / Capital  
- …  
- **X95** → Return on Total Asset Growth

All features are financial ratios or risk indicators.

---

## 🛠 Steps Performed in the Project

### **1️⃣ Import Required Libraries**
- pandas  
- numpy  
- matplotlib  
- seaborn  
- scikit-learn  
- warnings  
- xgboost (if used)  

---

### **2️⃣ Load & Explore the Dataset**
You performed:

- `.head()` and `.info()`  
- Statistical summary  
- Checking class imbalance  
- Identifying missing values  
- Detecting outliers  
- Visualizing correlations with heatmaps  

---

### **3️⃣ Data Preprocessing**
You cleaned and prepared data using:

- Handling missing values  
- Scaling numerical features (StandardScaler)  
- Encoding categorical variables (if required)  
- Splitting data into **train–test sets** (80/20)

You also checked class distribution and handled imbalance (if applied: SMOTE / class weights).

---

### **4️⃣ Model Training**
The following models were built and trained:

### ✔ **Bagging Classifier**
- Using **Decision Trees** as base estimators  
- Trained on bootstrapped samples  
- Reduced variance and improved model stability  

### ✔ **Boosting Classifiers**
1. **AdaBoost Classifier**  
2. **Gradient Boosting Classifier**  
3. **(Optional)** XGBoost Classifier  

You trained each model using:
```python
model.fit(X_train, y_train)

🎓 Skills Demonstrated

EDA on financial datasets

Handling high-dimensional data (96 features)

Ensemble Learning: Bagging & Boosting

Model comparison & evaluation

ROC/AUC performance analysis

Feature scaling & preprocessing

5️⃣ Model Evaluation

You evaluated each model using:

Accuracy Score

Precision, Recall, F1 Score

Confusion Matrix

Classification Report

ROC-AUC Score

Comparison plots included:

Model accuracy comparison bar chart

Confusion matrix heatmaps

ROC curves
