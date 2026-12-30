# 📊 Customer Churn Analysis Using Python

## 📌 Project Overview

Customer Churn Analysis is a data analytics project developed using Python in Jupyter Notebook. The purpose of this project is to analyze customer behavior, identify churn patterns, understand customer retention, and evaluate potential revenue loss.

In this project, customer, subscription, and customer support data were analyzed to generate meaningful business insights and support data-driven decision-making.

## 🎯 Project Objectives

- Analyze customer churn and retention.
- Identify factors associated with customer churn.
- Understand subscription and plan-wise churn patterns.
- Analyze customer support and escalation trends.
- Calculate important business KPIs.
- Identify customers with different churn risk levels.
- Generate actionable business recommendations.

## 🛠️ Tools & Technologies

- **Python** – Data Analysis
- **Jupyter Notebook** – Development Environment
- **Pandas** – Data Cleaning and Manipulation
- **NumPy** – Numerical Analysis
- **Matplotlib** – Data Visualization
- **Seaborn** – Statistical Visualization
- **SQLite & SQL** – Database Management and Queries

## 📂 Dataset Description

The project uses a simulated dataset containing 1,000 customer records, organized into three main tables:

**1. Customer Table**
- Customer ID, Name, Country, State, Gender, DOB

**2. Subscription Table**
- Subscription Type, Plan Type, Contract Type, Monthly Charges, CLTV, Churn Score, Churn Flag, and Date Information.

**3. Customer Support Table**
- Complaint Date, Escalation, CSAT Score, Call Number, and Customer Comments.

## 🔄 Project Workflow

**1. Database Creation & Data Extraction**
- Created SQLite database.
- Stored customer, subscription, and support data.
- Extracted data using SQL and Pandas.

**2. Data Cleaning & Preprocessing**
- Handled missing values.
- Checked duplicate records.
- Converted date columns into proper datetime format.
- Prepared datasets for further analysis.

**3. Data Integration & Feature Engineering**
- Merged multiple tables using Customer ID.
- Calculated customer tenure.
- Created churn risk categories.
- Prepared additional features for analysis.

**4. Exploratory Data Analysis (EDA)**
- Analyzed customer churn distribution.
- Examined subscription and plan-wise churn.
- Studied state-wise churn patterns.
- Explored customer support and escalation trends.

**5. Business KPI Analysis**
- Churn Rate
- Customer Retention Rate
- Average Revenue Per User (ARPU)
- Average Customer Tenure
- Revenue at Risk
- Customer Support Escalation Rate

**6. Data Visualization**
- Created charts and graphs using Matplotlib and Seaborn.
- Used statistical visualizations to understand customer behavior and identify patterns.

## 📈 Key Business Insights

| KPI | Result |
|---|---:|
| Total Customers | 1,000 |
| Churned Customers | 212 |
| Active Customers | 788 |
| Churn Rate | 21.20% |
| Retention Rate | 78.80% |
| ARPU | ₹849.21 |
| Revenue at Risk | ₹169,198 |

**Important Findings:**

- 21.20% of customers were classified as churned.
- The Basic plan recorded a higher churn rate compared to other plans.
- Mobile subscription had the highest number of churned customers.
- Customer support escalation is an important area to investigate.
- High-risk customers can be prioritized for retention strategies.

## 💡 Business Recommendations

- Focus on retaining customers with high churn risk.
- Improve customer experience and support services.
- Investigate churn patterns across subscription plans.
- Develop targeted customer retention campaigns.
- Monitor revenue at risk to reduce potential business losses.

## ▶️ How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open Jupyter Notebook.

```bash
jupyter notebook
```

4. Open the project notebook and run the cells sequentially.

## 📁 Project Structure

```text
Customer-Churn-Analysis/
│
├── customer_churn_analysis.ipynb
├── customer_churn.db
└── README.md
```

## 📚 Skills Gained

- Python for Data Analytics
- SQL and Database Management
- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Feature Engineering
- Business KPI Analysis
- Data Visualization
- Business Insights and Recommendations

## 👨‍💻 Author

**Arpan Patra**

Aspiring Data Analyst

Skills: Python | SQL | Excel | Power BI

Location: Jharkhand, India

⭐ If you find this project useful, feel free to explore the repository!
