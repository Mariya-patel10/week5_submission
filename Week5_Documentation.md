# Week 5 Project Documentation
# Customer Sales Analysis — Complete Guide

**Submitted by:** Mariya Patel
**Date:** 12 May 2026
**Internship Program:** Python Data Analysis — Week 5

---

## Table of Contents

1. Project Overview
2. Setup Instructions
3. Code Structure
4. Technical Details
5. Analysis Steps & Findings
6. Business Insights & Recommendations
7. Testing Evidence
8. Visual Documentation

---

## 1. Project Overview

### Description

This project performs a comprehensive customer sales analysis by combining two datasets — sales transaction data and customer churn data. The goal was to identify top customers, analyze purchasing patterns by region and product, track monthly revenue trends, and understand customer churn behavior using pandas data manipulation techniques.

### Objectives

- Load and merge two real datasets using pandas
- Clean and prepare data (handle missing values, convert dates, create new columns)
- Create at least 3 different types of aggregations (product revenue, monthly trends, churn by contract)
- Build a pivot table summarizing revenue by region and product
- Generate 4 professional visualizations using matplotlib
- Produce business insights and actionable recommendations

### Datasets Used

| File | Description | Rows | Columns |
|------|-------------|------|---------|
| sales_data.csv | Sales transactions (Jan–Apr 2024) | 100 | 7 |
| customer_data.csv | Customer churn and billing data | 100 | 9 |

**Sales columns:** Date, Product, Quantity, Price, Customer_ID, Region, Total_Sales

**Customer columns:** CustomerID, Tenure, MonthlyCharges, TotalCharges, Contract, PaymentMethod, PaperlessBilling, SeniorCitizen, Churn

---

## 2. Setup Instructions

### Requirements

- Python 3.x
- Jupyter Notebook
- pandas, matplotlib libraries

### Installation Steps

**Step 1:** Open VS Code terminal and navigate to the project folder:
```
cd week5_project
```

**Step 2:** Install all required libraries:
```
pip install -r requirements.txt
```

**Step 3:** Launch Jupyter Notebook:
```
jupyter notebook
```

**Step 4:** Open `customer_analysis.ipynb` in the browser tab that opens

**Step 5:** Run all cells using **Kernel → Restart & Run All**

### requirements.txt Contents
```
pandas
matplotlib
jupyter
```

---

## 3. Code Structure

### File Hierarchy

```
week5_project/
├── customer_analysis.ipynb   ← Main Jupyter Notebook (11 steps)
├── sales_data.csv            ← Sales transaction dataset (100 rows)
├── customer_data.csv         ← Customer churn dataset (100 rows)
├── requirements.txt          ← Python dependencies
└── screenshot.png            ← Terminal/notebook output screenshot
```

### Notebook Structure (11 Steps)

| Step | Title | What it Does |
|------|-------|-------------|
| 1 | Import & Load | Import libraries, load both CSVs |
| 2 | Explore Data | Display shape, columns, first rows |
| 3 | Data Cleaning | Handle nulls, remove duplicates, convert dates |
| 4 | Merge Datasets | Join sales and customer data on CustomerID |
| 5 | Overall Metrics | Total revenue, avg order, churn rate |
| 6 | Product & Region | Revenue grouped by product and region |
| 7 | Monthly Trend | Revenue grouped by month |
| 8 | Pivot Table | Region vs Product revenue matrix |
| 9 | Churn Analysis | Churn rate by contract type, multiple conditions filter |
| 10 | Visualizations | 4-chart dashboard (bar, pie, line, bar) |
| 11 | Recommendations | Business insights from findings |

---

## 4. Technical Details

### Libraries Used

| Library | Purpose |
|---------|---------|
| pandas | Data loading, cleaning, grouping, merging, pivot tables |
| matplotlib | Creating bar, pie, line charts |
| warnings | Suppressing non-critical output warnings |

### Key Functions & Methods

| Method | Used For |
|--------|---------|
| `pd.read_csv()` | Load CSV files into DataFrames |
| `df.merge()` | Join sales and customer datasets on matching ID |
| `df.groupby().sum()` | Aggregate revenue by product, region, month |
| `df.pivot_table()` | Create region × product revenue matrix |
| `pd.to_datetime()` | Convert Date column from string to datetime |
| `dt.strftime('%B')` | Extract month name from datetime |
| `df[(cond1) & (cond2)]` | Filter with multiple AND conditions |
| `df.isnull().sum()` | Check for missing values |
| `str.replace()` | Normalize Customer ID format for merging |
| `.map({1:'Churned', 0:'Retained'})` | Convert binary churn flag to readable label |

### Data Merging Logic

The two datasets use slightly different customer ID formats (`CUST001` in sales vs `C00001` in customers). A new column `CID` was created in the sales data by replacing `CUST` with `C00` to normalize the IDs before merging:

```python
sales['CID'] = sales['Customer_ID'].str.replace('CUST', 'C00', regex=False)
merged = sales.merge(customers, left_on='CID', right_on='CustomerID', how='left')
```

A `left` join is used so all 100 sales rows are kept even if some customers don't exist in the customer dataset.

### Aggregation Types (3 Required)

1. **Product Aggregation** — `groupby('Product')['Total_Sales'].sum()` — groups all rows by product and sums revenue
2. **Monthly Aggregation** — `groupby(['Month_Num','Month'])['Total_Sales'].sum()` — monthly revenue trend
3. **Churn Aggregation** — `groupby('Contract')['Churn'].mean()` — average churn rate per contract type

### Pivot Table

```python
pivot = sales.pivot_table(
    values='Total_Sales',
    index='Region',
    columns='Product',
    aggfunc='sum',
    fill_value=0
)
```

This creates a matrix where rows are regions (East, North, South, West) and columns are products. Each cell shows total revenue for that region-product combination.

---

## 5. Analysis Steps & Findings

### Overall Metrics

| Metric | Value |
|--------|-------|
| Total Revenue | Rs. 1,23,65,048 |
| Total Orders | 100 |
| Total Units Sold | 478 |
| Average Order Value | Rs. 1,23,650.48 |
| Customer Churn Rate | 12.0% |

### Revenue by Product

| Product | Revenue | Share |
|---------|---------|-------|
| Laptop | Rs. 38,89,210 | 31.4% |
| Tablet | Rs. 28,84,340 | 23.3% |
| Phone | Rs. 28,59,394 | 23.1% |
| Headphones | Rs. 13,84,033 | 11.2% |
| Monitor | Rs. 13,48,071 | 10.9% |

**Best Selling Product: Laptop**

### Revenue by Region

| Region | Revenue |
|--------|---------|
| North | Rs. 39,83,635 |
| South | Rs. 37,37,852 |
| East | Rs. 25,19,639 |
| West | Rs. 21,23,922 |

**Top Region: North**

### Churn Analysis

| Contract Type | Churn Rate |
|---------------|-----------|
| Month-to-month | 25.0% |
| Two year | 6.9% |
| One year | 2.9% |

**High-Risk Segment:** Month-to-month customers with tenure under 12 months — highest churn probability.

---

## 6. Business Insights & Recommendations

1. **Product Strategy** — Laptop generates 31.4% of total revenue. Bundle Laptop with Tablet (23.3%) for cross-selling campaigns.

2. **Regional Focus** — North and South together account for 62% of revenue. Increase marketing spend in East and West to unlock growth.

3. **Churn Reduction** — Month-to-month customers churn at 25% vs 2.9% for one-year contracts. Offer incentives to upgrade contract types.

4. **Retention Campaign** — New customers (Tenure < 12 months) on month-to-month plans are the highest risk segment. Target them with loyalty discounts within the first 3 months.

---

## 7. Testing Evidence

| Test | What Was Checked | Expected | Actual | Status |
|------|-----------------|----------|--------|--------|
| Load sales data | 100 rows, 7 columns | (100, 7) | (100, 7) | ✅ PASS |
| Load customer data | 100 rows, 9 columns | (100, 9) | (100, 9) | ✅ PASS |
| Missing values | No nulls in either dataset | 0 | 0 | ✅ PASS |
| Date conversion | Date col becomes datetime | datetime64 | datetime64 | ✅ PASS |
| Merge | All 100 sales rows retained | 100 | 100 | ✅ PASS |
| Total revenue | Sum of Total_Sales | 1,23,65,048 | 1,23,65,048 | ✅ PASS |
| Best product | Highest grouped revenue | Laptop | Laptop | ✅ PASS |
| Top region | Highest regional revenue | North | North | ✅ PASS |
| Churn rate | Mean of Churn column | 12.0% | 12.0% | ✅ PASS |
| Pivot table | 4×5 matrix (regions × products) | (4, 5) | (4, 5) | ✅ PASS |

---

## 8. Visual Documentation

> Screenshot is available as `screenshot.png` in the GitHub repository.

The screenshot shows the Jupyter Notebook running with all 11 cells executed, including:
- Dataset load and shape confirmation
- Merged dataset preview
- Full sales analysis report printout
- Pivot table output
- Churn analysis with multiple conditions filter
- 4-chart dashboard (Revenue by Product, Revenue by Region, Monthly Trend, Churn by Contract)
- Business recommendations output

---

*Project submitted as part of Python Internship — Week 5 Assignment*
