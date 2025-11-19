# 📘 Customer Churn Prediction – Comparative Study of Classification Algorithms

This repository presents a complete comparative analysis of several Machine Learning algorithms for predicting customer churn using the **Telco Customer Churn Dataset**. The project includes extensive preprocessing, model training, evaluation, and a final comparison to determine the best-performing classifier.

---

## 📂 Dataset Information

- **Dataset:** WA_Fn-UseC_-Telco-Customer-Churn.csv  
- **Total Records:** 7043  
- **Final Records after Cleaning:** 7032  
- **Target Variable:** `Churn` (Yes/No)  
- **Problem Type:** Binary Classification  

### **Key Feature Categories**
- **Customer Demographics:** gender, SeniorCitizen, Partner, Dependents  
- **Account Information:** tenure, Contract type, PaymentMethod, PaperlessBilling  
- **Subscribed Services:** InternetService, PhoneService, TechSupport, StreamingTV, etc.  
- **Charges:** MonthlyCharges, TotalCharges  

---

## 🔧 Data Preprocessing Steps

- Converted `TotalCharges` to numeric (some values were non-numeric strings)
- Removed rows with missing values  
- Dropped `customerID` as it is non-predictive  
- Applied **One-Hot Encoding** for all categorical features  
- Scaled numerical features using **StandardScaler**  
- Performed **Train-Test split:**  
  - **Training:** 75%  
  - **Testing:** 25%  

---

## 🤖 Models Implemented

The following six classification algorithms were trained:

- **k-Nearest Neighbors (kNN)**
- **Decision Tree Classifier**
- **Random Forest Classifier**
- **Naive Bayes (BernoulliNB)**
- **Support Vector Machine (SVC)**
- **Logistic Regression**

Each model was evaluated using accuracy and detailed classification metrics.

---

## 📊 Model Performance Comparison

| Model | Accuracy (%) |
|--------|--------------|
| **Logistic Regression** | **82.48** |
| Support Vector Machine (SVM) | 81.45 |
| Random Forest | 80.49 |
| k-Nearest Neighbors (kNN) | 77.19 |
| Naive Bayes (BernoulliNB) | 75.65 |
| Decision Tree | 74.74 |

### ✅ Best Model: **Logistic Regression**  
### 🚀 Strength Highlights:
- SVM: strong performance on scaled features  
- Random Forest: robust and stable  
- Naive Bayes: high recall for churn class  

---

## 📈 Evaluation Metrics

For each classifier, the following metrics were generated:

- Precision  
- Recall  
- F1-score  
- Support  
- Overall accuracy  

These metrics help evaluate how well each model handles the class imbalance (73% No Churn vs. 27% Yes Churn).

---

## 🧪 Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- scikit-learn  

---

## 📘 Project Report

A professional, detailed report is included inside the `Report` folder.  
It covers:

- Dataset summary  
- Preprocessing steps  
- Model descriptions  
- Evaluation results  
- Final comparison & conclusion  

---

## 🚀 Future Scope

- Hyperparameter tuning (GridSearchCV / RandomizedSearchCV)  
- SMOTE oversampling to fix class imbalance  
- Implementing XGBoost, LightGBM  
- Deploying as a web application or API  

---

## 👨‍💻 Author

**Shashwat S Ovhal**  
B.Tech – Electronics & Communication (AIML)  
MIT World Peace University, Pune  
Machine Learning & Data Science Enthusiast  

---

## ⭐ Support

If you like this project, kindly star ⭐ the repository.  
Contributions and suggestions are always welcome!

