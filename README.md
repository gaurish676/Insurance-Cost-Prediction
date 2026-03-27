# 🏥 Insurance Cost Prediction using Machine Learning

## 📌 Overview

This project focuses on predicting medical insurance costs based on individual attributes such as age, BMI, smoking habits, number of children, gender, and region.

It also includes a classification task to categorize individuals into **high-cost** and **low-cost** groups.

---

## 🎯 Problem Statement

Insurance charges vary significantly based on multiple personal and lifestyle factors. Manually analyzing these relationships is complex.

This project builds a machine learning system to:

* Predict insurance costs (Regression)
* Classify customers into cost categories (Classification)

---

## 📊 Dataset

* Dataset: Insurance dataset (CSV)
* Features:

  * Age
  * BMI
  * Children
  * Sex
  * Smoker
  * Region
* Target:

  * Charges (for regression)
  * High_cost (for classification)

---

## ⚙️ Machine Learning Models Used

### 🔹 Regression

* Linear Regression

### 🔹 Classification

* Logistic Regression
* Decision Tree
* Random Forest
* K-Nearest Neighbors (KNN)

---

## 🧪 Data Preprocessing

* Label Encoding for categorical variables
* Feature Scaling using StandardScaler
* Train-test split (80-20)

---

## 📈 Results

### Regression Performance:

* Mean Absolute Error (MAE)
* R² Score

### Classification Performance:

* Accuracy
* Confusion Matrix

👉 Random Forest performed best among classification models.

---

## 📊 Visualizations

* Actual vs Predicted plot
* Confusion matrices for:

  * Decision Tree
  * Random Forest
  * KNN

---

## 📁 Project Structure

```bash
data/           → dataset  
notebooks/      → Jupyter notebooks  
reports/        → project report  
results/        → output graphs  
```

---

## ▶️ How to Run

```bash
git clone https://github.com/your-username/insurance-cost-prediction.git
cd insurance-cost-prediction

pip install -r requirements.txt
jupyter notebook
```

---

## 📄 Project Report

📌 Full report available here:
[View Report](reports/final_report.pdf)

(Report includes methodology, results, and analysis)

---

## 🚀 Future Improvements

* Hyperparameter tuning
* Deploy as web app (Streamlit)
* Use advanced models (XGBoost, Gradient Boosting)

---

## 🛠 Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

---

## 👨‍💻 Author

Gaurish Bangera

---
