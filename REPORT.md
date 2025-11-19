# 📄 Comparative Study of Machine Learning Classification Algorithms on Telco Customer Churn Dataset

## 1. Introduction

Customer churn prediction is crucial for the telecom industry. Identifying customers likely to discontinue services helps companies plan retention strategies.  
This project performs a **comparative study of six classical ML classification algorithms** using the **Telco Customer Churn dataset**.

Algorithms analyzed:

- k-Nearest Neighbors (kNN)
- Decision Tree Classifier
- Random Forest Classifier
- Naive Bayes Classifier
- Support Vector Machine (SVM)
- Logistic Regression

The objective is to understand **which model performs best for churn prediction** and why.

---

## 2. Dataset Description

- **Dataset Name:** WA_Fn-UseC_-Telco-Customer-Churn.csv  
- **Total Records:** 7043  
- **Final Records after cleaning:** 7032  
- **Total Features:** 21  
- **Target Variable:** `Churn` (Yes/No)

### Feature Categories

- **Demographics:** gender, SeniorCitizen, Partner, Dependents  
- **Account Information:** tenure, Contract, PaymentMethod, PaperlessBilling  
- **Subscribed Services:** PhoneService, InternetService, StreamingTV, TechSupport, etc.  
- **Charges:** MonthlyCharges, TotalCharges  

### Class Distribution

- **No Churn:** ≈ 73.42%  
- **Yes Churn:** ≈ 26.58%  

This imbalance impacts model performance and must be considered.

---

## 3. Data Preprocessing

### 3.1 Missing Value Handling
- `TotalCharges` contained non-numeric entries  
- Converted to numeric using `errors='coerce'`  
- Removed 11 rows with missing values  
- Final dataset size: **7032 rows × 21 columns**

### 3.2 Feature Engineering
- Dropped `customerID`  
- `X` = all input features  
- `y` = churn labels

### 3.3 Encoding
Applied **One-Hot Encoding** to categorical features:  
`drop_first=True` used to avoid dummy variable trap.

Final feature count after encoding: **30**

### 3.4 Feature Scaling
- Scaled numerical features with **StandardScaler**
- Scaling is necessary for:
  - kNN  
  - SVM  
  - Logistic Regression  

---

## 4. Train-Test Split
- **Training Set:** 5274 samples (75%)  
- **Testing Set:** 1758 samples (25%)  

---

## 5. Models Implemented and Results

Six ML models were trained using default parameters.  
Here are the results:

---

### 5.1 k-Nearest Neighbors (kNN)
- **Accuracy:** 77.18%

| Metric | No | Yes |
|--------|-----|------|
| Precision | 0.84 | 0.56 |
| Recall | 0.86 | 0.52 |

---

### 5.2 Decision Tree Classifier
- **Accuracy:** 74.74%
- High overfitting due to depth and splits.

---

### 5.3 Random Forest Classifier
- **Accuracy:** 80.49%
- Better generalization than single decision tree.

Class performance summary:
- Excellent on majority class (No Churn)
- Lower recall for minority class (Yes Churn)

---

### 5.4 Naive Bayes Classifier (BernoulliNB)
- **Accuracy:** 75.65%
- Performs well on binary encoded data
- **Recall for churn class:** 0.80 (highest among all)

---

### 5.5 Support Vector Machine (SVM)
- **Accuracy:** 81.45%
- Very strong for high-dimensional, scaled data

---

### 5.6 Logistic Regression
- **Accuracy:** **82.48%** (BEST MODEL)
- Strong generalization
- Works very well with scaled and one-hot encoded data

---

## 6. Final Comparison of Models

| Model | Accuracy (%) |
|--------|--------------|
| **Logistic Regression** | **82.48** |
| Support Vector Machine (SVM) | 81.45 |
| Random Forest | 80.49 |
| kNN | 77.19 |
| Naive Bayes | 75.65 |
| Decision Tree | 74.74 |

### 🔥 Best Performer: **Logistic Regression**

### Additional Findings:
- **SVM** is the second-best model with strong performance  
- **Random Forest** is robust but weak on churn recall  
- **Naive Bayes** is a surprisingly strong baseline  
- **Decision Tree** underperforms due to overfitting  

---

## 7. Conclusion

This study shows that **Logistic Regression** performs the best among all six models for Telco customer churn prediction.  
Its advantages include:

- Excellent generalization  
- High accuracy  
- Balanced precision and recall  
- Works well with scaled + encoded features  

SVM and Random Forest are also strong contenders.  
Tree-based models struggle with imbalanced data unless tuned.

---

## 8. Future Scope

To improve the project further:

- Apply **hyperparameter tuning** (GridSearchCV, RandomizedSearchCV)  
- Use **SMOTE** to fix class imbalance  
- Train **Gradient Boosting models** like XGBoost, LightGBM  
- Deploy the final model using Flask / Streamlit  
- Add visual EDA and correlation heatmaps  

---

# ✔ End
