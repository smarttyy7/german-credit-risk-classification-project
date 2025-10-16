# Credit Risk Classification – Streamlit App ( TCS BFSI Garage Hackathon 25th April )

## 📘 Overview
This **Streamlit web application** allows users to interactively explore and classify credit risk based on user-provided inputs.  
It utilizes machine learning models trained on the **German Credit Dataset** to predict whether a customer is a *Good* or *Bad* credit risk.

---

## 🚀 Features
- **User Input Form:** Collects details like age, gender, job, housing status, credit amount, and more.  
- **Model Prediction Output:** Displays whether the customer is a “Good” or “Bad” risk.  
- **Model Performance Metrics:** Includes accuracy, precision, recall, F1-score, and confusion matrix.  
- **Interactive UI:** Simple and responsive interface built with Streamlit.  
- **Backend Model:** Built with LightGBM/XGBoost for high efficiency and accuracy.

---

## 🧠 Methodology

### 1. Dataset Overview
- Dataset contains **1000 entries** with **20 categorical/symbolic attributes**.  
- Each record represents an individual who has taken a credit, labeled as *good* or *bad* credit risk.

### 2. Data Preprocessing
- Removed unnamed index column.  
- Encoded categorical features using **LabelEncoder**.  
- Verified no missing values were present.  
- Assessed feature relationships using correlation analysis.  
- Ensured feature uniqueness and consistency.

### 3. Feature Engineering
- All symbolic features transformed into numerical format for model compatibility.  
- The **Risk** column was used as the target variable.

### 4. Model Selection
Implemented and compared the following classifiers:
- Decision Tree Classifier  
- Gradient Boosting Classifier  
- XGBoost Classifier  
- LightGBM Classifier

---

## 🧰 Tech Stack
- **Language:** Python  
- **Framework:** Streamlit  
- **Libraries:** pandas, numpy, scikit-learn, xgboost, lightgbm, matplotlib, seaborn  
- **Dataset:** German Credit Dataset  

---

## 💡 Why This Approach?
- **Label Encoding:** Efficiently converts categorical data to numerical labels.  
- **Tree-Based Models:** Handle categorical and numerical data well, robust to feature scaling.  
- **Model Comparison:** Provides benchmarking for selecting the most efficient algorithm.  
- **Ensemble Models:** Offer high accuracy and generalization capabilities.

---

## 📊 Results
- All models were evaluated using **accuracy**, **precision**, **recall**, **F1-score**, and **confusion matrix**.  
- **XGBoost** delivered the **best performance** due to its fast computation and effective handling of categorical data.  
- The models correctly identified most “Good” risks but had minor misclassifications for “Bad” risks (due to dataset imbalance).
![Results](images/model_performance_metrics.png)
---

## 📈 Data Exploration & Visualization
- Exploratory Data Analysis (EDA) performed on encoded data.  
- Correlation heatmaps and distribution plots used to visualize relationships between features and target variable.
![App Screenshot](images/credit_amount1.png)
![App Screenshot](images/credit_amount2.png)
![App Screenshot](images/correlation_heatmap.png)
---

## 🧾 Model Evaluation Reports
Included metrics:
- Confusion Matrix  
- Classification Report (Precision, Recall, F1-Score)
![App Screenshot](images/confusion_matrix.png)
![App Screenshot](images/classification_report_1.png)
![App Screenshot](images/classification_report_2.png)
---

## 🔮 Prediction
Users can input their data through the Streamlit interface to get instant predictions for credit risk classification.

![App Screenshot](images/streamlit_webpage_ui.jpg)
![App Screenshot](images/model_prediction.jpg)
---

## ✅ Conclusion
- Among all tested classifiers, **XGBoost** demonstrated the highest accuracy and generalization.  
- Proper **feature encoding** and **data cleaning** significantly improved model reliability.  
- The application provides a **user-friendly interface** for real-time credit risk assessment.
![App Screenshot](images/conclusion.png)
---
