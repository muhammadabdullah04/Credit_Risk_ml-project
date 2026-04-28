# Credit Risk Prediction using Machine Learning

This project focuses on predicting whether a customer will default on a credit card using machine learning models.

## 📊 Project Overview
The goal of this project is to build a classification model that can identify high-risk customers based on financial and demographic data.

## 📁 Dataset
The dataset contains customer information such as:
- Age, Income, Credit Score
- Credit Limit and Usage
- Employment Details
- Previous Default History

Target Variable:
- `credit_card_default` (0 = No Default, 1 = Default)

## 🔍 Exploratory Data Analysis (EDA)
Performed basic analysis to understand the dataset:
- Checked missing values
- Visualized target distribution
- Analyzed credit score and income patterns
- Used correlation heatmap to study relationships

## ⚙️ Data Preprocessing
- Removed unnecessary columns (customer_id, name)
- Filled missing values (median and mode)
- Applied Label Encoding for categorical variables
- Split data into training and testing sets
- Applied feature scaling where required

## 🤖 Models Used
- Logistic Regression
- Decision Tree
- Random Forest

## 📈 Model Evaluation
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC

## 🏆 Results
- Random Forest achieved the best overall performance
- Decision Tree showed highest precision
- Logistic Regression also performed well with stable results

## 🛠️ Tools & Libraries
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn

## 📌 Conclusion
Machine learning models can effectively predict credit risk. Random Forest provided the best balance between precision and recall for this dataset.

---

## 📬 Author
Muhammad Abdullah