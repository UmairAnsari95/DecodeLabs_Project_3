```markdown
# 📊 E-Commerce Orders — SQL Data Analysis

## 🚀 Project Overview

A comprehensive SQL-based analysis of an e-commerce orders dataset containing 1,200 transactions from January 2023 to June 2025. This project focuses on extracting meaningful business insights related to revenue performance, product trends, order fulfillment, payment behavior, marketing effectiveness, coupon strategy, and customer lifetime value (LTV).

Built as part of the DecodeLabs Data Analytics Industrial Training Program (Batch 2026), this project demonstrates practical skills in SQL querying, data analysis, business intelligence, and Python-based data workflows.

---

# 🎯 Business Objective

The objective of this project is to analyze e-commerce transaction data using SQL to identify key business patterns and performance indicators.

The analysis helps businesses:

- Identify high-performing products and revenue drivers.
- Understand sales trends over time.
- Monitor order fulfillment and operational health.
- Evaluate payment method performance.
- Measure marketing channel effectiveness.
- Analyze coupon impact on customer spending.
- Identify valuable customers for retention strategies.

---

# 🗂️ Dataset Description

Dataset: Dataset_for_Data_Analytics.xlsx

The dataset contains order-level information including customer details, product categories, transactions, payment methods, marketing sources, and order outcomes.

| Column | Description |
|---|---|
| OrderID | Unique identifier for each order |
| OrderDate | Date when the order was placed |
| CustomerID | Unique customer identifier |
| Product | Purchased product category |
| Quantity | Number of units purchased |
| UnitPrice | Price per individual unit |
| ShippingAddress | Customer delivery location |
| PaymentMethod | Transaction payment method |
| OrderStatus | Current order status |
| TrackingNumber | Shipment tracking identifier |
| ItemsInCart | Number of items at checkout |
| CouponCode | Applied discount coupon |
| ReferralSource | Customer acquisition channel |
| TotalPrice | Final order value |

---

# 🛠️ Tools & Technologies

- 🐍 Python 3 — Data processing and analysis
- 🐼 Pandas — Data loading and transformation
- 🗄️ SQLite — Relational database environment for SQL analysis
- 🔎 SQL — Data querying and aggregation
- 📈 Matplotlib — Data visualization
- 📓 Jupyter Notebook — Development environment

---

# 📁 Project Structure

```

├── Dataset_for_Data_Analytics.xlsx
│
├── Ecommerce_SQL_Data_Analysis.ipynb
│   └── Complete analysis containing all SQL queries
│
└── split_notebooks/
├── Q1_Product_Performance.ipynb
├── Q2_Monthly_Revenue_Trend.ipynb
├── Q3_Order_Status_Health.ipynb
├── Q4_Payment_Method_Performance.ipynb
├── Q5_Referral_Source_Effectiveness.ipynb
├── Q6_Coupon_Impact.ipynb
└── Q7_Top_Customers_LTV.ipynb

```

---

# 🔄 Analysis Workflow

1. Imported raw e-commerce data from Excel using Pandas.
2. Performed data loading and preparation.
3. Converted the dataset into an SQLite relational database.
4. Executed SQL queries using:
   - SELECT statements
   - WHERE filtering
   - GROUP BY operations
   - HAVING conditions
   - Aggregate functions
   - Ranking techniques
5. Analyzed query results using Python DataFrames.
6. Generated visual insights to support business interpretation.

---

# 🔍 SQL Analysis & Business Insights

| # | Analysis Area | Business Insight |
|---|---|---|
| 🖥️ Q1 | Product Performance Analysis | Identified top revenue-generating product categories to support inventory planning and sales optimization. |
| 📅 Q2 | Monthly Revenue Trend Analysis | Evaluated revenue patterns across 30 months to identify growth trends and seasonal fluctuations. |
| ⚠️ Q3 | Order Status Health Analysis | Examined cancellation and return patterns to identify fulfillment and customer experience improvement areas. |
| 💳 Q4 | Payment Method Performance | Compared payment channels based on order volume and revenue contribution. |
| 📣 Q5 | Referral Source Effectiveness | Analyzed customer acquisition channels to identify the strongest marketing sources. |
| 🏷️ Q6 | Coupon Impact Analysis | Measured how promotional campaigns influence customer spending behavior and order value. |
| 🏆 Q7 | Customer Lifetime Value Analysis | Identified high-value customers to support retention and loyalty strategies. |

---

# 📊 Key Outcomes

This project delivered insights into:

✅ Revenue-generating products and categories  
✅ Monthly sales performance trends  
✅ Operational risks from unsuccessful orders  
✅ Customer payment preferences  
✅ Marketing channel effectiveness  
✅ Promotional campaign impact  
✅ High-value customer identification  

---

# 💡 Skills Demonstrated

## Technical Skills

- SQL Query Writing
- Relational Database Analysis
- Data Cleaning & Transformation
- Exploratory Data Analysis
- Data Visualization
- Python Data Analytics

## Business Skills

- KPI Analysis
- Revenue Analysis
- Customer Value Analysis
- Marketing Performance Evaluation
- Data-Driven Decision Making

---

# 🚀 Future Improvements

Possible enhancements for this project:

- Build an interactive dashboard using Power BI or Tableau.
- Create automated SQL reporting workflows.
- Develop predictive models for customer churn and sales forecasting.
- Apply advanced customer segmentation techniques.

---

# 👨‍💻 Author

Umair Sajid

Aspiring Data Analyst | SQL | Python | Excel | Business Analytics

🔗 LinkedIn: Add your profile link  
🔗 GitHub: Add your profile link
```
