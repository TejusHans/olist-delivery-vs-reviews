# Olist: Do Late Deliveries Hurt Customer Reviews?

## Business question
Do orders delivered after the estimated date get lower review scores, and by how much?

## Dataset
Olist Brazilian E-Commerce public dataset (Kaggle): 9 linked tables covering orders, reviews, customers, sellers, products and payments.

## Approach
1. Loaded all CSV tables into Python with pandas.
2. Kept delivered orders only and calculated `days_late` as the actual delivery date minus the estimated delivery date.
3. Joined orders to reviews on `order_id` (96,353 orders).
4. Compared average review scores for on-time and late orders.

## Key finding
Late delivery cuts the average review score from 4.29 to 2.27. Only about 6.6% of orders were late (6,409 of 96,353), but those customers rated roughly 2 points lower on a 5-point scale.

| Group | Avg review score | Orders |
|---|---|---|
| On time | 4.29 | 89,944 |
| Late | 2.27 | 6,409 |

## Tools
Python, pandas, Google Colab

## Next steps
- [ ] Break the review drop down by how late the order was
- [ ] SQL queries on the same data
- [ ] Dashboard

## Notebook
[olist_delivery_vs_reviews.ipynb](link-to-notebook)
