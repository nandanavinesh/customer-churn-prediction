# Customer Churn Prediction & Retention Strategy Analysis

## Project Overview

This project analyzes telecom customer data to understand churn behavior and build a predictive machine learning model. The objective is to identify key factors influencing customer churn and provide actionable business insights for improving customer retention.

The project includes exploratory data analysis (EDA), data preprocessing, model building using Logistic Regression, and performance evaluation.

---

## Dataset

IBM Telco Customer Churn Dataset

The dataset contains customer-level information including:

- Demographic details  
- Contract type  
- Internet services  
- Tenure in months  
- Monthly charges  
- Total charges  
- Customer churn label  

Target Variable:
- `Churn Label` (0 = Not Churned, 1 = Churned)

---

## Data Preprocessing

The following preprocessing steps were performed:

- Handling missing values  
- Dropping irrelevant columns (Customer ID, location features, etc.)  
- Encoding categorical variables using one-hot encoding  
- Converting churn labels to binary format  
- Splitting data into training and testing sets (80-20 split)  
- Feature scaling using StandardScaler  

---

## Exploratory Data Analysis

Key insights from EDA:

- Customers on month-to-month contracts show significantly higher churn rates.
- Customers with lower tenure are more likely to churn.
- Higher monthly charges are associated with increased churn probability.
- Long-term contract customers have lower churn rates.

Visualizations created:

- Churn distribution
- Contract type vs churn
- Tenure vs churn (boxplot)
- Monthly charges vs churn
- ROC curve

---

## Model Development

Model Used:
- Logistic Regression (baseline classification model)

Steps:

1. Train-test split
2. Feature scaling
3. Model training
4. Prediction on test dataset

---

## Model Evaluation

Evaluation Metrics Used:

- Accuracy Score  
- Confusion Matrix  
- Classification Report (Precision, Recall, F1-Score)  
- ROC Curve and AUC Score  

The model achieved approximately 95% accuracy on the test dataset and demonstrated strong predictive performance.

---

## Business Recommendations

Based on the analysis:

- Provide retention offers for customers with short tenure.
- Encourage customers to switch from month-to-month to long-term contracts.
- Offer loyalty incentives to customers with high monthly charges.

These strategies can help reduce churn and improve long-term revenue stability.

---

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Seaborn  
- Matplotlib  
- Scikit-learn  

---

## Future Improvements

- Implement advanced models such as Random Forest or XGBoost  
- Perform hyperparameter tuning  
- Build a Streamlit or Flask dashboard for deployment  
- Create automated churn risk scoring pipeline  

---

## Author

Nandana Vinesh
Machine Learning Project – Customer Churn Prediction
