# 🏦 Intelligent Loan Underwriting Assistant — Deployment Dossier

## 📄 Project Overview
This repository contains an AI-powered prototype developed for an automated Loan Underwriting Assistant decision support system. The engine combines predictive machine learning models to calculate historical customer default probabilities with structural Generative AI rule execution to parse credit applications, map model feature importances, and output clean underwriting report summaries.

---

## 📊 Dataset Description
The model and platform process data using four primary assets placed within the workspace pipeline:
1. **`loan_applications.csv`**: Historical application training profiles containing data points mapped alongside default target values.
2. **`customer_remarks.csv`**: Synthetic text expansion files featuring over 500 demographic and financial risk profiles built using large language model prompts.
3. **`loan_policy.pdf`**: Internal underwriting rules used to establish guidelines for automated verification tasks.
4. **`new_applications.csv`**: Unseen applicant data structures used to test and demonstrate the operational status of the live Streamlit platform.

---

## ⚙️ Model Selection Rationale
A gradient-boosted decision tree algorithm framework (LightGBM/XGBoost) was chosen for deployment over standard random forests:
* **Probabilistic Precision**: Underwriting relies on finely calibrated continuous prediction thresholds rather than simple binary classifications.
* **Sparse Index Optimization**: Natively interprets sparse demographic matrices and feature distributions across indicators like `EXT_SOURCE_1` without distorting financial risk spreads.

---

## 🛠️ Instructions to Run the Application
Follow these commands inside your local VS Code terminal window to boot up the system interface:

1. **Install Dependencies**:
   ```bash
   pip install -r Requirements.txt
   ```
2. **Launch Server**:
   ```bash
   streamlit run app.py
   ```
3. **Access Interface**: Open your browser and navigate to `http://localhost:8501`.

---

## 📦 Libraries Used
* **`streamlit>=1.30.0`** — Main user interface layout and sidebar components.
* **`pandas>=2.0.0`** — Structural data ingestion, indexing, and tabular row sorting.
* **`numpy>=1.24.0`** — Underlying array matrix transformations.
* **`xgboost / lightgbm`** — High-performance tree classification processing engines.
* **`imbalanced-learn`** — SMOTE over-sampling pipeline stabilization tools.
* **`shap`** — Shapley Value mathematical model explanation framework.

---

## 📂 Folder Structure
```text
FINAL EXAM/
├── .vscode/
├── data/
│   ├── customer_remarks.csv
│   ├── loan_applications.csv
│   ├── loan_policy.pdf
│   └── new_applications.csv
├── models/
├── notebooks/
│   └── loan_underwriting_notebook.ipynb
├── screenshots/
│   ├── home_page.png
│   ├── input_form.png
│   ├── prediction_result.png
│   ├── model_explanation.png
│   ├── underwriting_report.png
│   └── workflow_demo.png
├── app.py
├── Readme.md
└── Requirements.txt
```

---

## 📸 Screenshots of the Deployed Application
Below are the visual reference captures verifying successful system deployment:

### 1. Application Home Page & Workflow Demo
![Application Home Page](screenshots/home_page.png)

### 2. Applicant Input Form
![Applicant Input Form](screenshots/input_form.png)

### 3. Prediction Result Analytics
![Prediction Result](screenshots/prediction_result.png)

### 4. Model Explanation / Feature Importance
![Model Explanation](screenshots/model_explanation.png)

### 5. AI-Generated Underwriting Report
![AI-Generated Underwriting Report](screenshots/underwriting_report.png)

---

## 📑 Sample Prediction Output (Task 5 Compliant JSON format)
When evaluating records from `new_applications.csv`, the application dynamically generates reports using this verified JSON structural format:

```json
{
    "Overall Risk Level": "LOW",
    "Key Risk Factors": [
        "Leverage Multiple within acceptable parameters.",
        "Strong External Score profile observed."
    ],
    "Positive Factors": [
        "Applicant maintains secure status in Working employment segment.",
        "Verified stable cash flows amounting to ₹719,999.92 annually."
    ],
    "Policy Compliance Summary": "Compliant with standard structural requirements outlined in loan_policy.pdf. Debt-To-Income cap within internal constraints.",
    "Recommendation to the Loan Officer": "PROCEED TO FAST-TRACK EXECUTION DISBURSEMENT",
    "Customer-Friendly Explanation": "Hello. Based on our evaluation tools, your profile matches our active risk tiers safely. Applicant shows stable income history with no recent job changes."
}
```
