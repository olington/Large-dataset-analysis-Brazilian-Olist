# Olist E-Commerce SQL Portfolio Project

**Dataset:** Brazilian E-Commerce Public Dataset by Olist (Kaggle), about 100k orders from 2016 to 2018
**Dialect:** PostgreSQL (notes on BigQuery/MySQL differences at the end)

## Tables used

| Table | Key columns |
|---|---|
| `orders` | order_id, customer_id, order_status, order_purchase_timestamp, order_delivered_customer_date, order_estimated_delivery_date |
| `order_items` | order_id, order_item_id, product_id, seller_id, price, freight_value |
| `order_payments` | order_id, payment_type, payment_installments, payment_value |
| `order_reviews` | review_id, order_id, review_score, review_creation_date |
| `customers` | customer_id, customer_unique_id, customer_city, customer_state |
| `products` | product_id, product_category_name |
| `sellers` | seller_id, seller_city, seller_state |
| `category_translation` | product_category_name, product_category_name_english |

Note: `customer_id` is unique per order. Use `customer_unique_id` to identify a real person across orders.

---

## Project structure suggestion

```
/olist-sql-portfolio
  README.md
  /sql
    01_filtering.sql
    02_aggregation.sql
    ...
  /docs
    schema_diagram.png
    insights.md
  /dashboard
    screenshots
```

For each section below, write: **Business question, Query, Key finding, Recommendation.**

---

## 1. Pulling and filtering: late deliveries in one state

**Question:** Which delivered orders in São Paulo arrived after the estimated date in 2018?

```sql
SELECT o.order_id,
       o.order_purchase_timestamp,
       o.order_estimated_delivery_date,
       o.order_delivered_customer_date,
       (o.order_delivered_customer_date::date - o.order_estimated_delivery_date::date) AS days_late
FROM orders o
JOIN customers c ON c.customer_id = o.customer_id
WHERE o.order_status = 'delivered'
  AND c.customer_state = 'SP'
  AND o.order_delivered_customer_date > o.order_estimated_delivery_date
  AND o.order_purchase_timestamp >= '2018-01-01'
ORDER BY days_late DESC
LIMIT 50;
```

## 2. Aggregation: monthly revenue and customer count

**Question:** How has revenue, order volume, and average order value trended by month?

```sql
SELECT DATE_TRUNC('month', o.order_purchase_timestamp) AS month,
       COUNT(DISTINCT o.order_id)                      AS orders,
       COUNT(DISTINCT c.customer_unique_id)            AS unique_customers,
       ROUND(SUM(oi.price)::numeric, 2)                AS revenue,
       ROUND((SUM(oi.price) / COUNT(DISTINCT o.order_id))::numeric, 2) AS avg_order_value
FROM orders o
JOIN order_items oi ON oi.order_id = o.order_id
JOIN customers c    ON c.customer_id = o.customer_id
WHERE o.order_status NOT IN ('canceled', 'unavailable')
GROUP BY 1
ORDER BY 1;
```

## 3. Joins: top product categories by revenue

**Question:** Which product categories generate the most revenue, and what do they cost to ship?

```sql
SELECT COALESCE(t.product_category_name_english, 'unknown') AS category,
       COUNT(*)                         AS items_sold,
       ROUND(SUM(oi.price)::numeric, 2) AS revenue,
       ROUND(AVG(oi.freight_value)::numeric, 2) AS avg_freight,
       ROUND((SUM(oi.freight_value) / SUM(oi.price) * 100)::numeric, 1) AS freight_pct_of_price
FROM order_items oi
JOIN products p ON p.product_id = oi.product_id
LEFT JOIN category_translation t ON t.product_category_name = p.product_category_name
GROUP BY 1
ORDER BY revenue DESC
LIMIT 15;
```

## 4. Cleaning and reshaping: customer value segments

**Question:** Can we group customers into low, medium, and high value tiers?

Show the cleaning steps explicitly: null handling, deduplication, and bucketing.

```sql
WITH customer_spend AS (
    SELECT c.customer_unique_id,
           COUNT(DISTINCT o.order_id) AS orders,
           SUM(p.payment_value)       AS total_spent
    FROM customers c
    JOIN orders o          ON o.customer_id = c.customer_id
    JOIN order_payments p  ON p.order_id = o.order_id
    WHERE o.order_status = 'delivered'
    GROUP BY 1
)
SELECT CASE
           WHEN total_spent >= 500 THEN 'high'
           WHEN total_spent >= 150 THEN 'medium'
           ELSE 'low'
       END AS segment,
       COUNT(*)                              AS customers,
       ROUND(AVG(total_spent)::numeric, 2)   AS avg_spent,
       ROUND(AVG(orders)::numeric, 2)        AS avg_orders
FROM customer_spend
GROUP BY 1
ORDER BY avg_spent DESC;
```

Add a short cleaning log to your README, for example: products with a null category (relabelled "unknown"), reviews with duplicate `review_id`s (deduplicated with `ROW_NUMBER()`), and delivered orders with a null delivery date.

## 5. Window functions: top sellers per state

**Question:** Who are the top 3 sellers by revenue in each state?

```sql
WITH seller_rev AS (
    SELECT s.seller_state,
           s.seller_id,
           SUM(oi.price) AS revenue
    FROM order_items oi
    JOIN sellers s ON s.seller_id = oi.seller_id
    GROUP BY 1, 2
),
ranked AS (
    SELECT *,
           RANK() OVER (PARTITION BY seller_state ORDER BY revenue DESC) AS rnk
    FROM seller_rev
)
SELECT seller_state, seller_id, ROUND(revenue::numeric, 2) AS revenue, rnk
FROM ranked
WHERE rnk <= 3
ORDER BY seller_state, rnk;
```

## 6. Window functions: month-over-month growth and running total

**Question:** How fast is revenue growing, and what is cumulative revenue to date?

```sql
WITH monthly AS (
    SELECT DATE_TRUNC('month', o.order_purchase_timestamp) AS month,
           SUM(oi.price) AS revenue
    FROM orders o
    JOIN order_items oi ON oi.order_id = o.order_id
    WHERE o.order_status = 'delivered'
    GROUP BY 1
)
SELECT month,
       ROUND(revenue::numeric, 2) AS revenue,
       ROUND(((revenue - LAG(revenue) OVER (ORDER BY month))
              / NULLIF(LAG(revenue) OVER (ORDER BY month), 0) * 100)::numeric, 1) AS mom_growth_pct,
       ROUND(SUM(revenue) OVER (ORDER BY month)::numeric, 2) AS running_revenue
FROM monthly
ORDER BY month;
```

## 7. Cohort and retention analysis

**Question:** Of customers who first bought in a given month, how many came back?

```sql
WITH first_orders AS (
    SELECT c.customer_unique_id,
           MIN(DATE_TRUNC('month', o.order_purchase_timestamp)) AS cohort_month
    FROM customers c
    JOIN orders o ON o.customer_id = c.customer_id
    GROUP BY 1
),
activity AS (
    SELECT DISTINCT c.customer_unique_id,
           DATE_TRUNC('month', o.order_purchase_timestamp) AS active_month
    FROM customers c
    JOIN orders o ON o.customer_id = c.customer_id
)
SELECT f.cohort_month,
       (EXTRACT(YEAR FROM age(a.active_month, f.cohort_month)) * 12
        + EXTRACT(MONTH FROM age(a.active_month, f.cohort_month)))::int AS months_since_first,
       COUNT(DISTINCT a.customer_unique_id) AS active_customers
FROM first_orders f
JOIN activity a ON a.customer_unique_id = f.customer_unique_id
GROUP BY 1, 2
ORDER BY 1, 2;
```

Expect low retention. Most Olist customers buy once, which is itself a finding worth writing up.

## 8. Investigation: why do review scores drop?

**Question:** Are low review scores (1 to 2 stars) driven by late delivery, specific categories, or specific regions?

```sql
WITH order_reviews_clean AS (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY review_creation_date DESC) AS rn
    FROM order_reviews
),
base AS (
    SELECT o.order_id,
           c.customer_state,
           r.review_score,
           CASE WHEN o.order_delivered_customer_date > o.order_estimated_delivery_date
                THEN 'late' ELSE 'on_time' END AS delivery_status
    FROM orders o
    JOIN customers c ON c.customer_id = o.customer_id
    JOIN order_reviews_clean r ON r.order_id = o.order_id AND r.rn = 1
    WHERE o.order_status = 'delivered'
      AND o.order_delivered_customer_date IS NOT NULL
)
SELECT delivery_status,
       COUNT(*) AS orders,
       ROUND(AVG(review_score)::numeric, 2) AS avg_score,
       ROUND(100.0 * SUM(CASE WHEN review_score <= 2 THEN 1 ELSE 0 END) / COUNT(*), 1) AS pct_low_scores
FROM base
GROUP BY 1;
```

Then repeat the same split by `customer_state`, by category, and by month to narrow down where the problem concentrates. Present it as a short story: symptom, hypotheses, evidence, conclusion.

## 9. Data quality checks

**Question:** Can the numbers be trusted before they go on a dashboard?

```sql
-- a) Duplicate keys
SELECT review_id, COUNT(*) FROM order_reviews GROUP BY 1 HAVING COUNT(*) > 1;

-- b) Orphaned records: items with no matching order
SELECT COUNT(*) AS orphan_items
FROM order_items oi
LEFT JOIN orders o ON o.order_id = oi.order_id
WHERE o.order_id IS NULL;

-- c) Unexpected nulls on delivered orders
SELECT COUNT(*) AS delivered_without_date
FROM orders
WHERE order_status = 'delivered' AND order_delivered_customer_date IS NULL;

-- d) Reconcile payments vs item totals per order
WITH item_tot AS (
    SELECT order_id, SUM(price + freight_value) AS items_total
    FROM order_items GROUP BY 1
),
pay_tot AS (
    SELECT order_id, SUM(payment_value) AS paid_total
    FROM order_payments GROUP BY 1
)
SELECT COUNT(*) AS mismatched_orders
FROM item_tot i
JOIN pay_tot p USING (order_id)
WHERE ABS(i.items_total - p.paid_total) > 1.00;
```

Document what you found and how you handled it. A short "known issues" table is very convincing.

## 10. Supporting other work: reusable views

**Question:** How do we let marketing, finance, and ops self-serve?

```sql
CREATE VIEW vw_order_summary AS
SELECT o.order_id,
       c.customer_unique_id,
       c.customer_state,
       o.order_status,
       o.order_purchase_timestamp::date AS order_date,
       SUM(oi.price)                    AS item_revenue,
       SUM(oi.freight_value)            AS freight,
       (o.order_delivered_customer_date::date - o.order_purchase_timestamp::date) AS days_to_deliver
FROM orders o
JOIN customers c    ON c.customer_id = o.customer_id
JOIN order_items oi ON oi.order_id = o.order_id
GROUP BY o.order_id, c.customer_unique_id, c.customer_state, o.order_status,
         o.order_purchase_timestamp, o.order_delivered_customer_date;
```

Connect this view to Tableau, Power BI, or Metabase for a simple dashboard: KPI cards (revenue, orders, AOV), a monthly trend, a state map, and a delivery-vs-review chart.

---

## Suggested order of work

1. Load the CSVs into Postgres and draw the schema diagram.
2. Run the data quality checks (section 9) first, since they shape every later query.
3. Do sections 1 to 6 for the core skills.
4. Do cohorts (7) and the investigation (8) as your two "showpiece" write-ups.
5. Build the views (10) and a dashboard on top of them.
6. Write the README with one insight per section.

## Dialect notes

- **BigQuery:** use `DATE_TRUNC(date_col, MONTH)`, `DATE_DIFF()`, and drop the `::numeric` casts.
- **MySQL:** use `DATE_FORMAT()` for month truncation and `DATEDIFF()`; window functions need MySQL 8+.
- **SQL Server:** use `DATEDIFF`, `EOMONTH`/`DATEFROMPARTS`, and `TOP` instead of `LIMIT`.

## Verify before publishing

Run every query against your own load of the data and sanity-check the results (for example, total revenue should match across sections 2 and 6 for the same filters). Table names may differ depending on how you import the Kaggle files, since they ship as `olist_orders_dataset.csv` and so on.
