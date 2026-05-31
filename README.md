# Customer-Shopping-Behavior-Analysis- (Python - SQL - Power BI)

### Project Overview
An end-to-end analysis of retail customer behavior — from data cleaning in Python to SQL querying in PostgreSQL and visualization in Power BI.

### Dataset Description
File: customer_shopping_behavior.csv

Contains customer-level retail records with the following key fields:

customer_id: Unique customer identifier

age: Customer age (binned into Young Adult / Adult / Middle-Aged / Senior)

gender: Male / Female

item_purchased: Product name

category: Product category

purchase_amount_(usd): Transaction value in USD

review_rating: Product rating (imputed by category median where missing)

discount_applied: Whether a discount was used (Yes/No)

frequency_of_purchases: Purchase cadence (Weekly, Monthly, etc.)

promo_code_used was dropped — it was identical to discount_applied in every row.

### Key Findings

Gender revenue: Compared total spend between male and female customers to guide marketing targeting.

Smart discount users: Identified customers who used discounts yet still spent above average — prime candidates for loyalty programs.

Top-rated products: Ranked the top 5 items by average review rating to inform inventory decisions.


### What I Learned

Using SQLAlchemy + df.to_sql() to push a cleaned DataFrame directly into PostgreSQL.

Category-grouped median imputation is better than a global mean for review ratings.

Writing SQL to answer real business questions - not just selecting data, but telling a story with it.
