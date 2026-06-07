# Customer Churn Prediction System

## Live Demo

🔗 **Streamlit Application:** [Add Your Streamlit Link Here]

---

## Project Overview

Customer churn is one of the most important business challenges faced by subscription-based companies. Acquiring new customers is often more expensive than retaining existing ones, making churn prediction critical for business growth.

This project uses Machine Learning to predict whether a telecommunications customer is likely to leave the company based on demographic information, account details, and service usage patterns.

The application provides real-time churn predictions through an interactive Streamlit web interface.

---

## Business Problem

Telecommunication companies lose significant revenue when customers discontinue their services.

The objective of this project is to:

* Identify customers at risk of churning
* Support proactive customer retention strategies
* Reduce customer acquisition costs
* Improve long-term customer value

---

## Dataset

Dataset: IBM Telco Customer Churn Dataset

Features include:

* Customer demographics
* Account information
* Contract type
* Payment methods
* Internet services
* Monthly charges
* Total charges
* Customer tenure

Target Variable:

* Churn = Yes (Customer leaves)
* Churn = No (Customer stays)

---

## Machine Learning Pipeline

### Data Preprocessing

* Missing values handled using Mean Imputation
* TotalCharges converted to numeric format
* One-Hot Encoding applied to categorical variables
* StandardScaler used for numerical features

### Feature Engineering

Categorical variables transformed using:

* pd.get_dummies()
* drop_first=True to reduce multicollinearity

### Train-Test Split

* Training Data: 80%
* Testing Data: 20%
* Random State: 42

---

## Model Development

### Baseline Model

Random Forest Classifier

Parameters:

* n_estimators = 100
* random_state = 42

### Hyperparameter Optimization

GridSearchCV was used to identify the best-performing model.

Parameters tuned:

* n_estimators
* max_depth
* min_samples_split
* min_samples_leaf

Cross Validation:

* 5-Fold Cross Validation

Optimization Metric:

* F1 Score

---

## Model Performance

### Tuned Random Forest Results

| Metric            | Score |
| ----------------- | ----- |
| Accuracy          | 81%   |
| Precision (Churn) | 69%   |
| Recall (Churn)    | 52%   |
| F1 Score (Churn)  | 59%   |

### Classification Report

| Class    | Precision | Recall | F1 Score |
| -------- | --------- | ------ | -------- |
| No Churn | 0.84      | 0.92   | 0.88     |
| Churn    | 0.69      | 0.52   | 0.59     |

---

## Key Business Insights

Customers were more likely to churn when they had:

* Month-to-month contracts
* Short tenure periods
* Higher monthly charges
* Electronic check payment methods
* Fiber optic internet services

Customers were less likely to churn when they had:

* Long-term contracts
* Longer tenure
* Additional support services
* Automatic payment methods

---

## Tech Stack

### Programming Language

* Python

### Libraries

* Pandas
* NumPy
* Scikit-Learn
* Streamlit
* Joblib

### Machine Learning

* Random Forest Classifier
* GridSearchCV
* StandardScaler
* SimpleImputer

---

## Project Structure

```text
telco-churn-prediction/
│
├── app.py
├── Customer_churn.ipynb
├── random_forest_model.pkl
├── model_columns.pkl
├── requirements.txt
├── README.md
└── WA_Fn-UseC_-Telco-Customer-Churn.csv
```

## Running Locally

Clone the repository:

```bash
git clone https://github.com/Dapsin19/telco-churn-prediction.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

---

## Future Improvements

* XGBoost implementation
* LightGBM comparison
* Feature importance visualization
* SHAP explainability
* Customer risk probability scoring
* Cloud deployment with Docker

---

