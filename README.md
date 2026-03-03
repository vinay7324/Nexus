# NexusGoods Sales Analysis Dashboard (Excel)

![Excel](https://img.shields.io/badge/Excel-Data%20Analysis-green)
![Data Analytics](https://img.shields.io/badge/Data%20Analytics-Business%20Insights-blue)
![Dashboard](https://img.shields.io/badge/Dashboard-Interactive-orange)

---

# Project Overview

This project analyzes **NexusGoods sales data** using **Microsoft Excel** to uncover insights related to revenue, order behavior, and product performance.

The goal of this project is to transform raw transactional data into meaningful insights using **data cleaning, Excel formulas, lookup functions, summary metrics, and an interactive dashboard**.

The final output is a **visual Excel dashboard** that helps stakeholders quickly understand sales performance and customer purchasing behavior.

---

# Business Problem

Companies generate large volumes of transactional sales data, but raw data alone cannot answer key business questions such as:

- What is the total revenue generated?
- How many orders were processed?
- What is the average order value?
- How many orders are classified as high-value purchases?
- Which product categories drive the most sales?

Without proper analysis, these insights remain hidden.

This project solves this problem by transforming raw data into a **structured analytical dashboard** that helps decision-makers monitor business performance.

---

# Dataset Description

The dataset contains transactional order data from **NexusGoods**, including information about products, categories, prices, and payments.

Main fields include:

| Column | Description |
|------|------|
| order_id | Unique identifier for each order |
| product_id | Product identifier |
| product_category_name | Original product category |
| product_category_name_english | English category name |
| price | Product price |
| freight_value | Shipping cost |
| payment_value | Total payment made by customer |

This dataset allows analysis of **sales performance and order value**.

---

# Data Preparation

Before building the dashboard, the dataset was cleaned and transformed.

### Steps performed:

- Checked for missing values
- Standardized column names
- Added calculated columns
- Extracted month information
- Classified high-value orders
- Created lookup mapping for categories

---

# Calculated Columns

Several calculated columns were created to support the analysis.

### Total Cost

Represents the combined value of product price and freight cost.

```
Total Cost = Price + Freight Value
```

---

### Order Month

A column called **Order_Month_Text** was created to extract the month of the order.

Example:

```
Mar-2026
```

This allows **monthly analysis of orders**.

---

### High Value Order

Orders were categorized based on their payment value.

Example logic:

```
IF(payment_value > threshold, "High", "Normal")
```

This classification helps identify **large transactions**.

---

### Profit Estimate

A placeholder column called **Profit_Estimate** was added for future profitability calculations.

Potential formula:

```
Profit = Revenue - Cost
```

---

# Lookup Table

A **Lookup sheet** was created to standardize product category names.

Example:

| Original Category | Standard Category |
|------|------|
| beleza_saude | health_beauty |
| informatica_acessorios | computers_accessories |
| automotivo | auto |
| cama_mesa_banho | bed_bath_table |
| moveis_decoracao | furniture_decor |

Functions used:

- VLOOKUP
- XLOOKUP
- INDEX + MATCH

This ensures **consistent category naming** across the dataset.

---

# Summary Metrics

A **Summary sheet** was created to calculate key performance indicators.

### KPIs calculated:

| Metric | Value |
|------|------|
| Total Orders | 500 |
| Total Revenue | 74,203.88 |
| Average Order Value | 148.40 |
| High Value Orders | 273 |

---

### Example formulas

Total Orders

```
=COUNT(order_id)
```

Total Revenue

```
=SUM(payment_value)
```

Average Order Value

```
=Total Revenue / Total Orders
```

High Value Orders

```
=COUNTIF(High_Value_Order,"High")
```

---

# Dashboard

The **Dashboard sheet** is the final visualization layer of the project.

It displays key business metrics and insights using Excel dashboard components.

### Dashboard Elements

- KPI Cards (Total Orders, Revenue, AOV, High Value Orders)
- Category sales insights
- Order value analysis
- Summary of key business metrics

The dashboard links directly to the **Summary sheet**, ensuring dynamic updates when data changes.

---

# Data Workflow

The overall workflow of the project:

```
Raw Dataset
     ↓
Data Cleaning & Calculated Columns
     ↓
Category Lookup Mapping
     ↓
Summary KPI Calculations
     ↓
Interactive Excel Dashboard
```

---

# Tools Used

- Microsoft Excel
- Excel Formulas
- Lookup Functions (VLOOKUP / XLOOKUP)
- Data Cleaning
- Dashboard Design

---

# Key Insights

From the analysis:

- Total orders processed: **500**
- Total revenue generated: **$74,203.88**
- Average order value: **$148.40**
- High-value orders represent a significant portion of total transactions

These insights help identify **customer purchasing patterns and revenue drivers**.

---

# Project File

```
NexusGoods_Excel_Project.xlsx
```

---

# Author

**Vinay Giri**

Aspiring Data Analyst  

Skills:
- Excel
- Power BI
- SQL
- Python
- Data Visualization
