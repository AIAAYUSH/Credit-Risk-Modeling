# 🚀 Credit Risk Modeling App

A machine learning-powered web application that predicts credit risk, default probability, and assigns a credit score & rating based on user financial details.

🔗 Live Demo: https://credit-risk-modeling-ml-new.streamlit.app/

---

## 📌 Overview

In today’s financial ecosystem, assessing creditworthiness is critical.  
This project leverages Machine Learning to evaluate loan applicants and estimate the probability of default.

It helps:
- Financial institutions reduce risk  
- Improve decision-making  
- Automate credit evaluation  

---

## 🎯 Features

- Predict Default Probability  
- Generate Credit Score  
- Assign Risk Rating (Good / Average / Poor)  
- Real-time predictions using Streamlit  
- ML model with preprocessing pipeline  

---

## 🧪 Input Parameters

- Age  
- Income  
- Loan Amount  
- Loan Tenure  
- Loan-to-Income Ratio  
- Avg DPD (Days Past Due)  
- Delinquency Ratio  
- Credit Utilization Ratio  
- Open Loan Accounts  
- Residence Type  
- Loan Purpose  
- Loan Type  

---

## 📊 Output

The application generates the following outputs based on the trained machine learning model:

- **Default Probability (%)**  
  Calculated using the logistic (sigmoid) function on the model’s output.  
  It represents the likelihood that a user will default on a loan.

- **Credit Score**  
  Derived from the probability of non-default.  
  The score is scaled between **300 to 900**, where:
  - Higher score → Lower risk  
  - Lower score → Higher risk  

- **Risk Rating**  
  Assigned based on the credit score:
  - 300 – 499 → Poor  
  - 500 – 649 → Average  
  - 650 – 749 → Good  
  - 750 – 900 → Excellent  
---

## 🧠 Tech Stack

- Python  
- Scikit-learn  
- Pandas  
- NumPy  
- Streamlit  
- Joblib  

---

## 🏗️ Project Structure
Credit-Risk-Modeling/
│
├── app/
│ ├── main.py
│ ├── prediction_helper.py
│ └── artifacts/
│ └── model_data.joblib
│
├── dataset/
├── requirements.txt
└── README.md

---
## ⚙️ Installation (Local Setup)

```bash
git clone https://github.com/AIAAYUSH/Credit-Risk-Modeling.git
cd Credit-Risk-Modeling

pip install -r requirements.txt

streamlit run app/main.py

```

Then open: http://localhost:8501 in your browser


---

## 🧠 Model Details

- Machine Learning model trained for credit risk prediction  
- Includes preprocessing (encoding + scaling)  
- Outputs probability and classification  

---

## 💡 Future Improvements

- Add SHAP explainability  
- Dashboard analytics  
- API deployment  
- User authentication  

---

## 🤝 Contribution

Contributions are welcome. Feel free to fork and improve the project.

---

## 📜 License

Apache 2.0 License

---

## 🙌 Author

Aayush Kumar  
B.Tech CSE (Data Science)  

---

## ⭐ Support

If you found this project useful:
- Star the repo  
- Share with others  

---

## 💬 Final Thought

"Behind every loan decision is a human story. This project aims to make those decisions smarter, fairer, and data-driven."
