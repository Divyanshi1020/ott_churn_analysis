# OTT_churn_analysis
This project analyses customer data to understand why customers leave. It covers data cleaning, exploratory analysis and visualisation in a Jupyter Notebook, and highlights patterns that could help improve retention.
# Customer Churn Analysis (OTT Subscriptions)

Why do people cancel a streaming subscription? I used this project to find out,
with a small dataset covering customer details, subscriptions and support complaints.

## What I did
- Pulled data from three SQL tables into Python using sqlite3 and pandas
- Cleaned it (data types, column names, missing values)
- Created new columns such as customer tenure
- Explored churn by plan, contract type and state
- Visualised the results with matplotlib and seaborn

## Tools
Python, SQL (SQLite), pandas, NumPy, matplotlib, seaborn

## What I found
- Churn rate is 28.6%, so about 71% of customers stayed
- Monthly subscribers churned far more than annual ones (55.6% vs 8.3%)
- Most churned customers were on the Basic plan
- Karnataka was the most affected state, and September 2024 the worst month
- Churn cost about 19% of monthly revenue

## Screenshots

### Churn rate by country
![churn_](churn_.png)

### Monthly churn trend
![churn_finding](churn_finding.png)
