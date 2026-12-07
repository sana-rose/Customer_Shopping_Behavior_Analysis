# Customer Shopping Behavior Analysis

**Python · Pandas · MySQL · SQL · Power BI**

An end-to-end data analytics project that turns 3,900 retail transactions into business insights on spending, customer segments, subscriptions and discounts, delivered through SQL analysis, an interactive Power BI dashboard, a written report and a presentation.

---

## Overview

A retail company wants to understand what drives customer purchases and loyalty so it can improve sales, engagement and marketing. This project answers the question:

> *How can the company use shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?*

**What I did**
- Cleaned and prepared the raw data in Python
- Answered 10 business questions with SQL
- Built an interactive Power BI dashboard
- Wrote a report and a presentation with recommendations

---

## Dataset

| Item | Details |
|---|---|
| Rows | 3,900 purchases |
| Columns | 18 (19 after feature engineering, minus 1 dropped duplicate) |
| Missing values | 37, all in `Review Rating` |
| Total revenue | about $233K (average purchase $59.76) |

**Key fields**
- **Customer:** age, gender, location, subscription status
- **Purchase:** item, category, purchase amount, season, size, color
- **Behavior:** discount applied, previous purchases, purchase frequency, review rating, shipping type, payment method

---

## Tools

| Purpose | Tools |
|---|---|
| Data cleaning and EDA | Python, Pandas, Jupyter Notebook |
| Database | MySQL, SQLAlchemy, PyMySQL |
| Analysis | SQL (CTEs, window functions, subqueries, conditional aggregation) |
| Dashboard and ETL | Power BI (Power Query, DAX) |
| Report and presentation | Word/PDF report, PowerPoint (Gamma) |

---

## Steps

**1. Data preparation (Python)**
- Loaded the CSV with Pandas and checked structure with `df.info()` and `df.describe()`
- Imputed the 37 missing review ratings using the **median rating of each category**
- Renamed columns to snake_case
- Created `age_group` (quartile-based: Young Adult, Adult, Middle-aged, Senior) and `purchase_frequency_days`
- Confirmed `promo_code_used` was identical to `discount_applied` and dropped it
- Loaded the cleaned data into MySQL with SQLAlchemy

**2. Analysis (SQL)**
Ran 10 queries covering revenue by gender, high-spending discount users, top-rated products, shipping comparison, subscriber behavior, discount-dependent products, customer segmentation, top products per category, repeat buyers vs. subscriptions, and revenue by age group.

**3. Visualization (Power BI)**
Used Power Query for the ETL steps (connect, transform, load) and DAX for KPI measures, then built the interactive dashboard.

**4. Reporting**
Summarized findings and recommendations in a written report and a presentation.

---

## Dashboard

![Customer Behavior Dashboard](images/dashboard.png)

- **KPI cards:** 3.9K customers, $59.76 average purchase, 3.75 average review rating
- **Charts:** subscription split, revenue and sales by category, revenue and sales by age group
- **Slicers:** subscription status, gender, category, shipping type

---

## Results

| Question | Finding |
|---|---|
| Revenue by gender | Male customers generate **$157,890 (68%)** vs. $75,191 for female customers |
| Revenue by age group | Young Adults lead (**$62,143**), followed by Middle-aged ($59,197), Adult ($55,978) and Senior ($55,763) |
| Subscriptions | Only **27%** of customers subscribe, and they spend about the same as non-subscribers ($59.49 vs. $59.87) |
| Repeat buyers | 27.6% of customers with more than 5 previous purchases subscribe, so loyalty and subscriptions are not linked |
| Shipping | Express averages $60.48 vs. $58.46 for Standard (about 3% higher) |
| Customer segments | **80% Loyal** (3,116), 18% Returning (701), 2% New (83) |
| Discounts | 839 customers used a discount and still spent above average; Hat (50%) and Sneakers (49.7%) are the most discount-dependent products |
| Top-rated products | Gloves (3.86), Sandals (3.84), Boots (3.82), Hat (3.80), Handbag (3.78) |
| Top categories | Clothing leads with 1,737 of 3,900 purchases; top sellers are Jewelry, Blouse, Pants, Sandals and Jacket |

**Recommendations**
- **Rethink subscriptions:** subscribers don't spend more, so add real subscriber benefits before pushing sign-ups
- **Grow the New and Returning base:** the customer base is already 80% Loyal, so acquisition and early-stage retention matter more
- **Review discount policy:** balance sales boosts against margin, especially on discount-heavy products
- **Target high-revenue groups:** focus campaigns on male and Young Adult customers
- **Promote top-rated products** in marketing campaigns

---


## Repository Structure

```
├── customer_shopping_behavior.csv
├── customer_behavior_analysis.ipynb
├── customer_behavior_sql_queries.sql
├── customer_behavior_dashboard.pbix
├── Customer_Shopping_Behavior_Analysis_Report.pdf
├── Customer-Shopping-Behavior-Analysis.pptx
└── images/
    └── dashboard.png
```

---

## Author

**Amlan Mohanty**
[GitHub](https://github.com/amlanmohanty1)
