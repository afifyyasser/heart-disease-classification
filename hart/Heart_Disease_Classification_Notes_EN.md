# 📝 Heart Disease Classification Project Notes

## 🎯 Project Objective
**Goal:** Build and train a machine learning model to classify the likelihood of a patient having heart disease (HeartDisease) with the highest possible recall for the positive class (patient).  
**Primary Metric:** Recall for **Class 1 (Patient)** = **94%**.

## 🧹 Preprocessing & Feature Engineering

| Decision / Action | Observation & Analysis |
|-------------------|------------------------|
| **Handling Zero Values** | Zero values in *Cholesterol* and *RestingBP* were converted to NaN due to being medically illogical. |
| **Feature Engineering: `Cholesterol_is_zero`** | A new binary feature was created. Highly correlated with heart disease → improved prediction. |
| **Encoding Categorical Variables** | Applied **Binary Encoding** and **One-Hot Encoding** to all categorical columns. |
| **Imputing Missing Values** | Used **KNN Imputer (K=5)** — best method for medical datasets. |
| **Scaling** | Applied **StandardScaler** on both training and test sets. |
| **Data Splitting** | 80% training / 20% testing using **Stratified Split** to preserve class distribution. |

## 📈 Model Performance Comparison

| Model | Accuracy | Recall (Patient Class) | Key Notes |
|-------|----------|------------------------|------------|
| **KNN Classifier** | **91.85%** | **94%** | Best performing model, excellent at detecting positive cases. |
| **Random Forest** | 89% – 90% | 91% – 92% | Strong and stable performance. |
| **Logistic Regression** | 88.5% | 90% | Good baseline linear model. |

## 🥇 Final Model: KNN Classifier

**Selected Model:** K-Nearest Neighbors (KNN) Classifier  
**Accuracy:** 91.85%  
**Recall (Class 1):** 0.94  

**Conclusion:**  
The model demonstrates exceptional capability in predicting heart disease, successfully achieving the project's objective of maximizing recall for positive cases to minimize missed diagnoses.
