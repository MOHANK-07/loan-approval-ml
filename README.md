# 🏦 Loan Approval Prediction — Machine Learning

This repository contains the Machine Learning development work for my Loan Approval Prediction project.

The goal is to predict whether a loan application is likely to be **Approved** or **Rejected** based on applicant, financial, asset, and loan information.

The trained model is later used by a FastAPI backend and connected to a web frontend.

---

## 📌 Project Overview

The Machine Learning workflow used in this project is:

**Dataset → Data Cleaning → Train/Test Split → Missing Value Handling → Feature Preprocessing → Model Training → Model Evaluation → Stacking Ensemble → Saved Model**

---

## 📊 Dataset

The dataset contains **4,269 loan applications**.

The target variable is:

`loan_status`

The model uses the following features:

| Feature                    | Description                 |
| -------------------------- | --------------------------- |
| `no_of_dependents`         | Number of dependents        |
| `education`                | Education status            |
| `self_employed`            | Self-employment status      |
| `income_annum`             | Annual income               |
| `loan_amount`              | Requested loan amount       |
| `loan_term`                | Loan repayment term         |
| `cibil_score`              | CIBIL credit score          |
| `residential_assets_value` | Value of residential assets |
| `commercial_assets_value`  | Value of commercial assets  |
| `luxury_assets_value`      | Value of luxury assets      |
| `bank_asset_value`         | Value of bank assets        |

---

## 🧹 Data Preprocessing

The dataset was separated into:

* Features (`X`)
* Target (`y`)

The data was then divided into training and testing sets.

A test size of **20%** was used with `random_state=42`.

Stratified splitting was used to maintain the class distribution between training and testing data.

### Missing Values

Missing values in `residential_assets_value` were handled using the **median value calculated from the training data**.

The same training median was then used for the test data.

This prevents information from the test set from influencing the preprocessing process.

### Feature Scaling

`StandardScaler` was used for models that require feature scaling.

The scaler was fitted only on the training data and then used to transform both training and test data.

---

## 🤖 Machine Learning

A **Stacking Ensemble** approach was used for the final loan approval prediction model.

The trained model was saved using **Joblib** and later used by the FastAPI backend.

The saved model files are used in the deployment repository.

---

## 📈 Model Performance

The final model achieved:

### Test Accuracy

**98.71%**

Full test-set validation:

| Metric              |       Result |
| ------------------- | -----------: |
| Test samples        |          854 |
| Correct predictions |          843 |
| Wrong predictions   |           11 |
| Accuracy            | **98.7119%** |

The validation confirmed that the deployed FastAPI model produced the expected predictions on the test dataset.

---

## 📓 Notebook

The complete Machine Learning development process is available in:

**`loan_approval_model.ipynb`**

The notebook contains the development and experimentation process used to build the loan approval prediction model.

---

## 🚀 Deployment

The trained model is used by a FastAPI backend.

The overall project architecture is:

**Machine Learning Notebook**
↓
**Trained Stacking Model**
↓
**FastAPI Backend**
↓
**HTML / CSS / JavaScript Frontend**
↓
**User**

### Live Application

**Frontend:**
[https://loan-approval-frontend-t6xc.onrender.com](https://loan-approval-frontend-t6xc.onrender.com)

**Backend:**
[https://loan-approval-api-jn83.onrender.com](https://loan-approval-api-jn83.onrender.com)

---

## 🛠️ Technologies

* Python
* Pandas
* Scikit-learn
* XGBoost
* Joblib
* Google Colab
* FastAPI
* HTML
* CSS
* JavaScript
* GitHub
* Render

---

## 📁 Repository Structure

```text
loan-approval-ml/
│
├── loan_approval_model.ipynb
│
└── README.md
```

---

## ⚠️ Disclaimer

This project is created for educational and demonstration purposes.

The Machine Learning prediction should not be considered a real financial or loan approval decision.

---

## 👨‍💻 Author

**Mohan K**

GitHub:
[https://github.com/MOHANK-07](https://github.com/MOHANK-07)
