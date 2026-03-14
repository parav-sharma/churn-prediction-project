# 📉 FinTech Customer Churn Prediction

## 📌 Project Overview
A machine learning pipeline to predict customer churn in a digital banking platform using 10,000 customer records. Includes an interactive Tableau dashboard for business stakeholders.

## 📊 Interactive Dashboard
🔗 [View Live Tableau Dashboard](https://public.tableau.com/app/profile/parav.sharma3848/viz/FinTechCustomerChurnAnalysis/CustomerChurnAnalysisDashboard)

## 🔍 Key Findings
- **Germany** has double the churn rate (~32%) compared to France and Spain (~16%)
- Customers aged **45-55** have the highest churn risk
- Customers with **3-4 products** churn significantly more than single product holders
- **1,713 customers** identified as High Risk for immediate retention action

## 📈 Model Results
| Model | AUC-ROC |
|-------|---------|
| Logistic Regression | ~0.77 |
| Random Forest | ~0.85 |
| Gradient Boosting | ~0.86 |

🏆 **Gradient Boosting achieved the best performance**

## 🛠️ Tech Stack
- **Python** (Pandas, NumPy, Scikit-learn, Imbalanced-learn)
- **Visualisation:** Matplotlib, Seaborn, Tableau Public
- **Dataset:** [Bank Customer Churn — Kaggle](https://www.kaggle.com/datasets/mathchi/churn-for-bank-customers)

## 📁 Project Structure
```
churn-prediction-project/
│
├── churn_prediction.ipynb         # Main notebook
├── churn_tableau_data.csv         # Enriched data for Tableau
├── confusion_matrices.png         # Model comparison
├── feature_importance_roc.png     # Feature importance & ROC curves
├── churn_balance.png              # Churn distribution
├── requirements.txt               # Dependencies
└── README.md                      # This file
```

## 🚀 How to Run
1. Clone this repository
2. Install dependencies: `pip install -r requirements.txt`
3. Download dataset from Kaggle and place `churn.csv` in root folder
4. Open and run `churn_prediction.ipynb`
5. Open Tableau dashboard via the link above

## 👤 Author
**Parav Sharma**

📧 sparav35@gmail.com | [LinkedIn](https://linkedin.com/in/paravsharma)
```

---

## Push to GitHub

Run these in the terminal one by one:
```
python -m pip freeze > requirements.txt
```
```
git init
```
```
echo churn.csv > .gitignore
```
```
git add .
```
```
git commit -m "Initial commit: Churn Prediction ML Pipeline with Tableau Dashboard"