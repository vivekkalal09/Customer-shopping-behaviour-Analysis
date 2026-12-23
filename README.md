# Customer Shopping Behavior Analysis

An end-to-end data analysis project on 3,900 retail purchases, using **Python** for cleaning, **PostgreSQL** for business analysis and **Power BI** for visualization.

## Objective

Uncover spending patterns, customer segments, product preferences and subscription behavior to support business decisions.

## Dataset

- **Size:** 3,900 rows, 18 columns
- **Customer details:** age, gender, location, subscription status
- **Purchase details:** item, category, amount, season, size, color
- **Behavior:** discount applied, promo code used, previous purchases, purchase frequency, review rating, shipping type
- **Missing data:** 37 values in the review rating column

## Tools

| Stage | Tool |
|---|---|
| Cleaning and EDA | Python (pandas) |
| Analysis | PostgreSQL |
| Dashboard | Power BI |

## Workflow

### 1. Data preparation (Python)
- Explored the data with `df.info()` and `df.describe()`
- Filled missing review ratings with the median rating of each product category
- Renamed columns to snake_case
- Created `age_group` and `purchase_frequency_days` features
- Dropped `promo_code_used` as redundant with `discount_applied`
- Loaded the cleaned data into PostgreSQL

### 2. Business questions (SQL)
1. Revenue by gender
2. Discount users who spent above the average purchase amount
3. Top 5 products by average review rating
4. Average purchase amount: Standard vs. Express shipping
5. Spend and revenue: subscribers vs. non-subscribers
6. Top 5 products by share of discounted purchases
7. Customer segmentation: New, Returning, Loyal
8. Top 3 products in each category
9. Subscription status of repeat buyers (more than 5 purchases)
10. Revenue by age group

### 3. Dashboard (Power BI)
An interactive dashboard with KPI cards, filters, and views of subscription status, gender, category, age group and top products.

<!-- Add a dashboard screenshot as images/dashboard.png, then remove these comment markers
![Dashboard](images/dashboard.png)
-->

## Key Insights

| Metric | Value |
|---|---|
| Total revenue | $233,081 |
| Average purchase amount | $59.76 |
| Average review rating | 3.75 |

- **Gender:** male customers generated 67.7% of revenue. This reflects their larger number (2,652 of 3,900), as average purchase value is similar for both genders.
- **Category:** Clothing leads ($104,264), followed by Accessories ($74,200), Footwear ($36,093) and Outerwear ($18,524).
- **Subscriptions:** only 27% of customers subscribe, and their average spend ($59.49) is close to that of non-subscribers ($59.87).
- **Repeat buyers:** 27.6% of them subscribe, about the same as the overall rate.
- **Segments:** 3,116 Loyal, 701 Returning and 83 New customers.
- **Discounts:** Hat (50%), Sneakers (49.7%) and Coat (49.1%) have the highest share of discounted purchases.
- **Shipping:** Express orders average $60.48 and Standard orders $58.46.
- **Age:** Young Adults contribute the most revenue ($62,143).

## Recommendations

- **Grow subscriptions:** test member benefits such as exclusive offers or early access.
- **Strengthen loyalty:** tailor follow-ups and rewards to each customer segment.
- **Optimize discounts:** compare sales and profit on heavily discounted products.
- **Improve positioning:** promote products with both strong sales and high ratings.
- **Target marketing:** test campaigns by age group, category and gender before shifting budget.

## How to Run

1. Clone this repository.
2. Install the Python libraries: `pip install pandas sqlalchemy psycopg2-binary jupyter`
3. Create a PostgreSQL database and update the connection details in the Python script.
4. Run the Python script to clean and load the data.
5. Run the SQL queries in pgAdmin or `psql`.
6. Open the `.pbix` file in Power BI Desktop.

## Acknowledgement

Project material from the [WeXllent YouTube channel](https://youtube.com/@c_wexllent).

## Author

**Vivek Kalal**
