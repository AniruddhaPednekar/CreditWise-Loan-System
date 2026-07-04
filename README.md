# 💳 CreditWise Loan System

An intelligent **Machine Learning-based Loan Approval Prediction System** that helps financial institutions automate the loan approval process by predicting whether a loan application should be **Approved** or **Rejected** based on an applicant's financial and personal information.

---

## 📌 Project Overview

Traditional loan approval processes are often manual, time-consuming, and prone to inconsistencies. This project uses historical loan application data to build a classification model that assists loan officers in making faster, more accurate, and unbiased lending decisions.

The system analyzes multiple applicant attributes such as income, credit score, employment status, debt-to-income ratio, savings, collateral value, and more to predict loan approval.

---

## 🎯 Problem Statement

Financial institutions face two major challenges:

- Good customers may get rejected due to manual evaluation.
- High-risk customers may get approved, resulting in financial losses.

This project aims to solve these challenges by developing a Machine Learning model capable of predicting loan approval before final human verification.

---

## 🗂 Dataset Features

The dataset includes the following applicant information:

- Applicant Income
- Co-applicant Income
- Employment Status
- Age
- Marital Status
- Number of Dependents
- Credit Score
- Existing Loans
- Debt-to-Income (DTI) Ratio
- Savings Balance
- Collateral Value
- Loan Amount
- Loan Term
- Loan Purpose
- Property Area
- Education Level
- Gender
- Employer Category

**Target Variable**

- **Loan Approved**
  - 1 → Approved
  - 0 → Rejected

---

## 🛠 Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📊 Machine Learning Workflow

- Data Loading
- Exploratory Data Analysis (EDA)
- Data Cleaning
- Missing Value Handling
- Feature Encoding
- Feature Scaling
- Train-Test Split
- Model Training
- Model Evaluation
- Prediction

---

## 🤖 Machine Learning Algorithms

The project experiments with classification algorithms such as:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbors (if implemented)
- Support Vector Machine (if implemented)

---

## 📈 Model Evaluation

Performance is evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

---

## 📁 Project Structure

```
CreditWise-Loan-System/
│
├── credit_wise_loans.ipynb
├── loan_approval_data.csv
├── CreditWise Loan System.pdf
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/your-username/CreditWise-Loan-System.git
```

Navigate into the project

```bash
cd CreditWise-Loan-System
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
credit_wise_loans.ipynb
```

---

## 📌 Future Improvements

- Build a Streamlit web application
- Deploy the model on Render or Hugging Face Spaces
- Hyperparameter tuning
- Cross-validation
- Model explainability using SHAP/LIME
- REST API using Flask/FastAPI
- Docker containerization

---

## 👨‍💻 Author

**Aniruddha Pednekar**

- LinkedIn: https://www.linkedin.com/in/aniruddhapednekar/
- GitHub: https://github.com/AniruddhaPednekar
- Portfolio: https://aniruddha04.lovable.app/

---

## ⭐ If you found this project helpful

Give this repository a ⭐ on GitHub!
