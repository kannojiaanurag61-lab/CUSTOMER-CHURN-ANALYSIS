# 📉 Customer Churn Analysis

An exploratory data analysis (EDA) of a telecom customer dataset to understand **who is leaving, and why**. The project uses Python to clean the data, visualize churn patterns across customer demographics, account details, and subscribed services, and surface the factors most associated with churn.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4c72b0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

---

## 🎯 Problem Statement

Customer churn directly hurts revenue, and acquiring a new customer typically costs more than retaining an existing one. This project analyzes customer data to:

- Measure the overall churn rate
- Identify which customer segments are most likely to leave
- Understand the role of contract type, tenure, services, and payment method in churn

## 📂 Dataset

**Telco Customer Churn dataset** (`Customer Churn.csv`), where each row represents one customer.

| Feature Group | Columns |
|---|---|
| **Demographics** | `gender`, `SeniorCitizen`, `Partner`, `Dependents` |
| **Account info** | `tenure`, `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges` |
| **Services** | `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies` |
| **Target** | `Churn` (Yes/No) |

## 🛠 Tools & Technologies

- **Python**
- **Pandas**: data cleaning and manipulation
- **NumPy**: numerical operations
- **Matplotlib**: plotting
- **Seaborn**: statistical visualizations
- **Jupyter Notebook**: interactive analysis

## 🧹 Data Cleaning & Preparation

- Inspected the dataset with `info()`, `describe()`, and null checks
- Found `TotalCharges` stored as text because of blank-space entries; replaced blanks with `0` and converted the column to `float`
- Checked for duplicate `customerID` values
- Converted `SeniorCitizen` from `0/1` to `no/yes` to make charts easier to read

## 🔍 Analysis Performed

| Area | Visualization |
|---|---|
| Overall churn | Count plot and pie chart of churned vs. retained customers |
| Gender | Churn count by gender |
| Senior citizens | Churn count, customer count, and 100% stacked bar of churn percentage |
| Tenure | Histogram of tenure split by churn status |
| Contract type | Churn count by contract (month-to-month, one year, two year) |
| Services | 3×3 grid of count plots covering phone, internet, security, backup, protection, support, and streaming services |
| Payment method | Churn count by payment method |

## 💡 Key Insights

- **Overall churn rate is about 26.5%**, so roughly 1 in 4 customers has left.
- **Senior citizens churn at a higher rate** than non-seniors.
- **New customers are the most at risk.** Customers in their first 1–2 months churn heavily, while long-tenure customers tend to stay.
- **Month-to-month contracts churn far more** than one-year or two-year contracts.
- **Fiber optic internet customers show higher churn.**
- **Customers without add-on services churn more.** Those with no Online Security, Online Backup, Device Protection, or Tech Support are more likely to leave.
- **Phone Service, Streaming TV, and Streaming Movies have a comparatively weak impact** on churn.
- **Electronic check users churn more** than customers on other payment methods.

## 🚀 Recommendations

1. **Focus on early-tenure retention**: onboarding offers, welcome support, and check-ins during the first few months.
2. **Move customers off month-to-month plans** with discounts or perks for one- and two-year contracts.
3. **Bundle security and support services** (Online Security, Backup, Device Protection, Tech Support), since customers who use them stay longer.
4. **Investigate fiber optic service quality and pricing**, given its higher churn.
5. **Encourage automatic payment methods** over electronic checks with incentives.
6. **Design targeted retention campaigns for senior citizens.**

## 📁 Project Structure

```
customer-churn-analysis/
│
├── Customer Churn.csv            # Dataset
├── Customer_Churn_analysis.ipynb # Analysis notebook
├── images/                       # (optional) saved charts
└── README.md
```

## ▶️ How to Run

1. **Clone the repository**
```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
```

2. **Install dependencies**
```bash
   pip install pandas numpy matplotlib seaborn jupyter
```

3. **Make sure `Customer Churn.csv` is in the same folder** as the notebook.

4. **Launch Jupyter and run all cells**
```bash
   jupyter notebook Customer_Churn_analysis.ipynb
```

## 🔮 Future Scope

- Build a **churn prediction model** (Logistic Regression, Random Forest, XGBoost)
- Analyze the relationship between **MonthlyCharges / TotalCharges** and churn
- Segment customers with **clustering** for targeted retention
- Create an interactive **Power BI or Tableau dashboard**
- Compute **customer lifetime value (CLV)** for at-risk segments

## 👤 Author

Anurag Kannojia
