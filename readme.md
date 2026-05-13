# Cloud Kitchen PNL Dashboard

## Project Overview

The Cloud Kitchen PNL Dashboard is a business intelligence and financial analytics project developed using Python, Streamlit, and Plotly.  

The project analyzes operational and financial performance of cloud kitchen stores across different cities and provides interactive dashboards for business decision-making.

This dashboard helps management teams monitor:

- Revenue performance
- Store profitability
- EBITDA analysis
- Operational variance
- Discount impact
- Store-level KPIs

---

# Business Objective

The main objective of this project is to:

- Analyze cloud kitchen financial performance
- Identify profitable and loss-making stores
- Track operational variance
- Optimize discount strategies
- Improve business profitability
- Support data-driven business decisions

---

# Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data Analysis |
| Pandas | Data Processing |
| NumPy | Numerical Operations |
| Plotly | Interactive Visualization |
| Streamlit | Dashboard Development |
| Matplotlib | Exploratory Data Analysis |

---

# Dataset Features

The dataset contains monthly operational and financial information of cloud kitchen stores.

## Main Columns

- MONTH
- CITY
- STORE
- STATUS
- ORDER COUNT
- CART SALES
- DISCOUNT
- NET REVENUE
- IDEAL FOOD COST
- GROSS MARGIN
- KITCHEN EBITDA
- VARIANCE
- REVENUE COHORT
- EBITDA CATEGORY
- EBITDA COHORT

---

# Feature Engineering

Additional features created during preprocessing:

- YEAR
- MONTH_NAME
- QUARTER
- AOV (Average Order Value)
- DISCOUNT PERCENT

---

# Data Preprocessing

The following preprocessing steps were performed:

- Missing value checking
- Duplicate record checking
- Datetime conversion
- Outlier detection using IQR
- Feature engineering
- Data validation
- Business-based outlier handling

---

# Dashboard Features

## KPI Section

- Total Revenue
- Total Orders
- Average EBITDA
- Average Variance

---

# Dashboard 1 — Kitchen Level PNL

Includes:

- Revenue by City
- Monthly Revenue Trend
- Top 10 Revenue Stores
- Gross Margin vs EBITDA
- Discount Analysis
- Revenue Heatmap
- Top vs Bottom Stores Analysis

---

# Dashboard 2 — Variance Dashboard

Includes:

- Variance by Revenue Cohort
- EBITDA Category Distribution
- Variance Trend by Month
- Store Count by Revenue Cohort

---

# Business Insights

Key insights identified from the analysis:

- Revenue concentration in top-performing stores
- Excessive discounting reduces EBITDA
- High operational variance impacts profitability
- City-wise performance differences exist
- High revenue does not always mean high profitability

---

# Recommendations

- Optimize discount strategies
- Reduce operational variance
- Improve food cost control
- Expand high-performing stores
- Implement predictive analytics

---

# Project Structure

```plaintext
Cloud_Kitchen_PNL_Project/

│
├── app.py
├── analysis.ipynb
├── Cleaned_csv.csv
├── requirements.txt
├── README.md
├── Project_Report.docx
│
├── Dashboard_Screenshots/
│
└── assets/
