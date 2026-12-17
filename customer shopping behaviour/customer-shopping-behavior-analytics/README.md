# Customer Shopping Behavior & Revenue Attribution Analytics

End-to-end retail analytics project combining **Python** data cleaning and feature engineering, **PostgreSQL** business querying, and an interactive **Microsoft Power BI** dashboard to analyze customer spending patterns, discount elasticity, shipping preferences, and subscription conversion opportunities.

---

## Executive Summary

Analyzing **3,900 retail purchase transactions** across **18 features** (**$233,081 USD** total gross sales), this project builds an automated Python-to-PostgreSQL pipeline, answers **10 core business questions** in SQL, and delivers an interactive Power BI dashboard and executive report.

| Metric | Value |
| :--- | :--- |
| Total Transactions | **3,900** |
| Total Gross Revenue | **$233,081.00 USD** |
| Average Order Value (AOV) | **$59.76 USD** |
| Loyal Customers (>10 prior purchases) | **79.90% (3,116 customers)** |
| Repeat Buyers (>5 purchases) Not Subscribed | **72.44% (2,518 customers)** |

---

## Tech Stack

- **Data Cleaning & ETL:** Python (`Pandas`, `SQLAlchemy`, `psycopg2-binary`), Jupyter Notebook
- **Database & SQL Analytics:** PostgreSQL (CTEs, `ROW_NUMBER()` Window Functions, `CASE WHEN`, Subqueries, Aggregations)
- **Business Intelligence & Reporting:** Microsoft Power BI (KPI Cards, Donut & Bar Charts, Multi-Attribute Slicers), Executive PDF Report

---

## Project Workflow

### 1. Python ETL & Feature Engineering (`CustomerShoppingBehaviour.ipynb`)
- Loaded `customer_shopping_behavior.csv` (3,900 rows, 18 columns) and audited null values and summary statistics.
- Imputed missing `Review Rating` values using the **category-level median** (`groupby('Category').transform(...)`).
- Standardized all column names to `snake_case` and renamed `purchase_amount_(usd)` to `purchase_amount`.
- Engineered `age_group` quartiles (`Young Adult`, `Adult`, `Middle-Aged`, `Senior`) via `pd.qcut` and mapped `frequency_of_purchases` to numeric `purchase_frequency_days`.
- Verified `discount_applied` and `promo_code_used` were 100% identical and dropped the redundant `promo_code_used` column before loading the cleaned table (`customer`) into **PostgreSQL** via `SQLAlchemy`.

### 2. PostgreSQL Business Analysis (`customer_behavior_analysis.sql`)
Answered 10 analytical business questions directly in SQL:
1. **Revenue by Gender:** Male vs. female customer revenue attribution (`$157,890` vs. `$75,191`).
2. **High-Value Discount Users:** Customers who used a discount while still spending above AOV.
3. **Top-Rated Products:** Top 5 items by average review rating.
4. **Shipping Type Comparison:** Average purchase amount for `Standard` (`$58.46`) vs. `Express` (`$60.48`) shipping.
5. **Subscription Spend Comparison:** Customer counts, average spend, and total revenue by `subscription_status`.
6. **Discount Dependency:** Top 5 products with the highest percentage of discounted purchases.
7. **Lifecycle Segmentation (CTE + `CASE WHEN`):** Segmented buyers into `New` (`1` prior purchase), `Returning` (`2–10`), and `Loyal` (`>10`).
8. **Top 3 Products per Category (`ROW_NUMBER()`):** Ranked top-selling items partitioned by category.
9. **Repeat-Buyer Subscription Gap:** Evaluated subscription rate among repeat buyers (`>5` previous purchases).
10. **Generational Revenue Contribution:** Ranked total revenue across engineered `age_group` cohorts.

### 3. Power BI Dashboard (`customer_behavior.pbix`)
- **KPI Cards:** Numbers of Customers, Average Review Rating, Average Purchase Amount.
- **Visuals:** Subscription Status Donut Chart; Total Purchase Amount & Customer Count by Category and Age Group.
- **Interactive Slicers:** `subscription_status`, `gender`, `category`, and `shipping_type`.

---

## Key Business Insights

1. **Repeat-Buyer Subscription Gap:** **72.44%** of repeat buyers (`>5` prior purchases) are not enrolled in the loyalty subscription program, and subscribers currently spend virtually the same per order (`$59.49`) as non-subscribers (`$59.87`). Adding tiered VIP perks creates a direct recurring-revenue opportunity.
2. **Female Average Order Value Advantage:** Female shoppers spend slightly more per order (`$60.25`) than male shoppers (`$59.54`), while representing only `32%` of total buyers (`1,248` vs. `2,652`), highlighting an acquisition reach opportunity.
3. **Conditional Discount Thresholds:** High-spending discount users (`839` customers) average `$79.79` per order and generate `$66,944` (`28.7%` of sales), supporting minimum-spend thresholds over flat discounts.

---

## Dashboard Preview

> *Export a screenshot from `customer_behavior.pbix` into an `images/` folder and link it here:*
> - `images/customer_behavior_dashboard.png`

---

## Repository Structure

```text
customer-shopping-behavior-analytics/
├── CustomerShoppingBehaviour.ipynb                      # Python EDA, cleaning, feature engineering & PostgreSQL load
├── customer_behavior_analysis.sql                       # 10 PostgreSQL analytical queries
├── customer_behavior.pbix                               # Interactive Power BI dashboard
├── customer_shopping_behavior.csv                       # Source dataset (3,900 rows)
├── Customer_Shopping_Behavior_Analysis_Final_Report.pdf # Executive analytical report
├── images/                                              # Dashboard screenshots for GitHub preview
├── requirements.txt                                     # Python dependencies
├── .gitignore                                           # Excludes checkpoints and local secrets
└── README.md                                            # Project documentation
```

---

## How to Run Locally

1. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Configure PostgreSQL Connection:**
   - Create a PostgreSQL database named `customer_behavior`.
   - Set your database credentials via environment variables (avoid hardcoding passwords in the notebook).
3. **Run ETL & SQL Queries:**
   - Execute `CustomerShoppingBehaviour.ipynb` to clean the CSV and load the `customer` table into PostgreSQL.
   - Run `customer_behavior_analysis.sql` against the `customer_behavior` database.
4. **Open Power BI Report:**
   - Open `customer_behavior.pbix` in Power BI Desktop to explore the interactive visuals.
