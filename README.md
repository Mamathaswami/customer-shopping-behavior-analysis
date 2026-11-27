# Customer Shopping Behavior Analysis

End-to-end analysis of customer shopping behavior using **Python, PostgreSQL and Power BI**, built to answer one business question: *how can a retailer use shopping data to identify trends, improve customer engagement, and optimize marketing and product strategy?*

![Customer Behaviour Dashboard](dashboard/dashboard.png)

[View the Customer Behaviour Dashboard (PDF)](dashboard/Customer_Behaviour_Dashboard.pdf)

## Project Overview
- **Dataset:** 3,900 transactions, 18 columns, sourced from [amlanmohanty1/customer-trends-data-analysis-SQL-Python-PowerBI](https://github.com/amlanmohanty1/customer-trends-data-analysis-SQL-Python-PowerBI/blob/main/customer_shopping_behavior.csv)
- **Covers:** demographics, product and category, purchase amount, season, discounts, previous purchases, review rating, shipping type, subscription status
- **Deliverables:** cleaned dataset, SQL analysis, interactive Power BI dashboard, project report

## Tools Used
| Stage | Tools |
|---|---|
| Data cleaning and feature engineering | Python (Pandas, NumPy), Jupyter Notebook |
| Data storage and analysis | PostgreSQL, SQL |
| Visualization | Power BI Desktop |

## Workflow
1. **Data preparation (Python):**
   - Loaded the data and checked its structure with `df.info()` and `.describe()`
   - Found 37 missing values in `review_rating` and filled them with the median rating of each product category
   - Renamed columns to snake_case
   - Created `age_group` (age bins) and `purchase_frequency_days`
   - Dropped `promo_code_used` because it duplicated `discount_applied`
   - Loaded the cleaned DataFrame into PostgreSQL
2. **Analysis (SQL):** 10 business questions using aggregations, subqueries, CTEs and window functions
3. **Dashboard (Power BI):** connected to PostgreSQL, with KPI cards, charts and slicers for subscription status, gender, category and shipping type

## Key Insights
- **Male customers generate about 68% of revenue** (157,890 vs 75,191 for female customers).
- **Only 27% of customers are subscribers**, and they spend about the same as non-subscribers (avg $59.49 vs $59.87), so subscriptions are not yet driving higher spend.
- **Most customers are already loyal:** 3,116 of 3,900 have more than 10 previous purchases, 701 are returning and 83 are new. Yet 2,518 of the repeat buyers (more than 5 purchases) are not subscribed.
- **Young Adults contribute the most revenue** (62,143), followed by Middle-aged (59,197), Adult (55,978) and Senior (55,763). Differences between age groups are small.
- **Express shipping users spend slightly more** than Standard users ($60.48 vs $58.46).
- **Discounts are used heavily:** 839 customers used a discount and still spent above the average purchase amount. Hat (50%), Sneakers (49.7%) and Coat (49.1%) have the highest discount rates.
- **Top-rated products:** Gloves (3.86), Sandals (3.84) and Boots (3.82).
- **Best sellers:** Jewelry (Accessories), Blouse (Clothing), Sandals (Footwear), Jacket (Outerwear).

## Business Recommendations
- **Boost subscriptions:** add exclusive benefits for subscribers, since most repeat buyers haven't joined.
- **Reward loyalty:** run loyalty programs that keep repeat buyers engaged.
- **Review discount policy:** balance sales boosts with margin control, especially on heavily discounted products.
- **Product positioning:** feature top-rated and best-selling items in campaigns.
- **Targeted marketing:** focus on high-revenue age groups and express-shipping users.

## Repository Structure
```
├── dashboard/   # dashboard screenshot and PDF export
├── data/        # dataset (CSV)
├── notebooks/   # Python notebook
├── reports/     # project report and business problem document
├── sql/         # SQL queries
└── README.md
```

## Files in this Repository
| File | Description |
|---|---|
| [notebooks/Customer_Shopping_Behavior_Analysis.ipynb](notebooks/Customer_Shopping_Behavior_Analysis.ipynb) | Python notebook: data cleaning and feature engineering |
| [sql/customer_behavior_sql_queries.sql](sql/customer_behavior_sql_queries.sql) | 10 SQL queries for business analysis |
| [data/customer_shopping_behavior.csv](data/customer_shopping_behavior.csv) | Dataset |
| [dashboard/Customer_Behaviour_Dashboard.pdf](dashboard/Customer_Behaviour_Dashboard.pdf) | Power BI dashboard export |
| [reports/Business Problem Document.pdf](reports/Business%20Problem%20%20Document.pdf) | Business problem statement |
| [reports/Customer Shopping Behavior Analysis.pdf](reports/Customer%20Shopping%20Behavior%20Analysis.pdf) | Project report |
## How to Run
1. Run the notebook in `notebooks/` to clean the data and load it into PostgreSQL (table: `customer`). Add your own database credentials and never commit your password.
2. Run the queries in `sql/customer_behavior_sql_queries.sql`.
3. Connect Power BI Desktop to the PostgreSQL database to rebuild the dashboard.

## Credits
Dataset and project reference: [amlanmohanty1/customer-trends-data-analysis-SQL-Python-PowerBI](https://github.com/amlanmohanty1/customer-trends-data-analysis-SQL-Python-PowerBI)

## Author
**Swami Mamatha**
[LinkedIn](https://linkedin.com/in/swami-mamatha-30505428b) · [GitHub](https://github.com/Mamathaswami)
