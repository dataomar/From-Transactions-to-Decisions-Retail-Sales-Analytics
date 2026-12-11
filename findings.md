# Findings: Retail Sales Performance Analysis

![Dashboard preview](dashboard.png)

Data: 531,146 cleaned transaction lines (1 Dec 2018 – 9 Dec 2019). Net revenue = sales minus cancellations. See `sql/01_load_and_clean.sql` for how the data was cleaned. Queries below are written for SQLite; small syntax changes are needed for MySQL (for example `STR_TO_DATE` for dates and `DATEDIFF` instead of `julianday`).

## 1. Headline numbers
**Business question:** How big is the business, and how much is lost to returns?

```sql
SELECT ROUND(SUM(line_total))                                         AS net_revenue,
       ROUND(SUM(CASE WHEN is_cancellation=0 THEN line_total END))    AS gross_revenue,
       ROUND(-SUM(CASE WHEN is_cancellation=1 THEN line_total END))   AS returned_value,
       COUNT(DISTINCT CASE WHEN is_cancellation=0 THEN transaction_no END) AS orders,
       COUNT(DISTINCT customer_no)                                    AS customers,
       ROUND(SUM(CASE WHEN is_cancellation=0 THEN line_total END) * 1.0 /
             COUNT(DISTINCT CASE WHEN is_cancellation=0 THEN transaction_no END), 2) AS avg_order_value
FROM sales;
```

**Result**

| Net revenue | Gross revenue | Returned value | Orders | Customers | Avg order value |
|---|---|---|---|---|---|
| 59,615,399 | 60,938,555 | 1,323,155 | 19,788 | 4,737 | 3079.57 |

**What it means:** Returns remove about 2.2% of gross sales. That is small overall, but it is concentrated in a few products (see section 8).

## 2. Monthly revenue trend
**Business question:** Is revenue growing, and is there seasonality?

```sql
WITH m AS (
  SELECT substr(order_date,1,7) AS month, SUM(line_total) AS revenue
  FROM sales GROUP BY 1)
SELECT month, ROUND(revenue) AS revenue,
       ROUND(100.0*(revenue - LAG(revenue) OVER (ORDER BY month)) /
             LAG(revenue) OVER (ORDER BY month), 1) AS pct_growth
FROM m ORDER BY month;
```

**Result**

| Month | Net revenue | MoM growth % |
|---|---|---|
| 2018-12 | 4,217,197 | – |
| 2019-01 | 3,638,085 | -13.7 |
| 2019-02 | 3,291,956 | -9.5 |
| 2019-03 | 4,339,649 | 31.8 |
| 2019-04 | 3,405,989 | -21.5 |
| 2019-05 | 4,521,866 | 32.8 |
| 2019-06 | 4,401,862 | -2.7 |
| 2019-07 | 4,495,988 | 2.1 |
| 2019-08 | 4,605,702 | 2.4 |
| 2019-09 | 6,529,256 | 41.8 |
| 2019-10 | 6,964,999 | 6.7 |
| 2019-11 | 7,712,836 | 10.7 |
| 2019-12 | 1,490,014 | -80.7 |

**What it means:** Monthly revenue is roughly 3.3M–4.6M from December to August, then jumps to 6.5M–7.7M in September–November, which points to strong seasonal demand. December 2019 is partial (data ends 9 Dec), so its drop is not a real decline.

## 3. Top 10 products
**Business question:** Which products drive the most revenue?

```sql
SELECT product_name, SUM(quantity) AS units, ROUND(SUM(line_total)) AS revenue
FROM sales GROUP BY product_no, product_name
ORDER BY revenue DESC LIMIT 10;
```

**Result**

| Product | Units sold (net) | Net revenue |
|---|---|---|
| Popcorn Holder | 56,431 | 583,075 |
| World War 2 Gliders Asstd Designs | 53,751 | 556,158 |
| Cream Hanging Heart T-Light Holder | 35,359 | 451,164 |
| Assorted Colour Bird Ornament | 36,346 | 419,558 |
| Pack Of 72 Retrospot Cake Cases | 36,208 | 388,181 |
| Rabbit Night Light | 30,634 | 327,294 |
| Jumbo Bag Red Retrospot | 47,260 | 289,854 |
| Regency Cakestand 3 Tier | 13,008 | 288,752 |
| Mini Paint Set Vintage | 26,437 | 284,871 |
| Party Bunting | 18,028 | 282,536 |

**What it means:** The best sellers are low-price, high-volume items. These are the products to keep in stock and to feature in marketing.

## 4. Revenue by country
**Business question:** Where does revenue come from?

```sql
SELECT country, ROUND(SUM(line_total)) AS revenue,
       ROUND(100.0*SUM(line_total)/(SELECT SUM(line_total) FROM sales),1) AS pct_of_total
FROM sales GROUP BY country ORDER BY revenue DESC LIMIT 8;
```

**Result**

| Country | Net revenue | % of total |
|---|---|---|
| United Kingdom | 49,336,199 | 82.8 |
| Netherlands | 2,147,811 | 3.6 |
| EIRE | 1,659,054 | 2.8 |
| Germany | 1,348,562 | 2.3 |
| France | 1,316,145 | 2.2 |
| Australia | 988,562 | 1.7 |
| Sweden | 396,043 | 0.7 |
| Switzerland | 358,146 | 0.6 |

**What it means:** The United Kingdom accounts for 82.8% of revenue. Growth outside the UK is the main expansion opportunity, but it also means the business depends heavily on one market.

## 5. Customer concentration
**Business question:** How dependent is the business on its best customers?

```sql
WITH cust AS (
  SELECT customer_no, SUM(line_total) AS rev FROM sales
  WHERE customer_no IS NOT NULL GROUP BY customer_no),
ranked AS (SELECT rev, NTILE(5) OVER (ORDER BY rev DESC) AS quintile FROM cust)
SELECT quintile, COUNT(*) AS customers, ROUND(SUM(rev)) AS revenue,
       ROUND(100.0*SUM(rev)/(SELECT SUM(rev) FROM cust),1) AS pct_of_revenue
FROM ranked GROUP BY quintile ORDER BY quintile;
```

**Result**

| Customer group (1 = top 20%) | Customers | Net revenue | % of revenue |
|---|---|---|---|
| 1 | 948 | 43,003,115 | 72.1 |
| 2 | 948 | 9,357,211 | 15.7 |
| 3 | 947 | 4,494,867 | 7.5 |
| 4 | 947 | 2,115,198 | 3.5 |
| 5 | 947 | 662,840 | 1.1 |

**What it means:** The top 20% of customers generate 72.1% of net revenue. Losing a few of them would hurt, so retention of this group is a priority.

## 6. One-time vs repeat customers
**Business question:** How many customers come back?

```sql
WITH c AS (
  SELECT customer_no, COUNT(DISTINCT transaction_no) AS orders
  FROM sales WHERE customer_no IS NOT NULL AND is_cancellation=0
  GROUP BY customer_no)
SELECT CASE WHEN orders=1 THEN 'One-time' ELSE 'Repeat' END AS segment,
       COUNT(*) AS customers,
       ROUND(100.0*COUNT(*)/(SELECT COUNT(*) FROM c),1) AS pct
FROM c GROUP BY 1;
```

**Result**

| Segment | Customers | % |
|---|---|---|
| One-time | 1,577 | 33.4 |
| Repeat | 3,140 | 66.6 |

**What it means:** 33.4% of customers bought only once. A win-back or second-purchase offer for these customers is a low-cost growth lever.

## 7. Customer segments (RFM)
**Business question:** Which customers should be rewarded, re-engaged, or left alone?

```sql
WITH base AS (
  SELECT customer_no,
         julianday((SELECT MAX(order_date) FROM sales)) - julianday(MAX(order_date)) AS recency_days,
         COUNT(DISTINCT transaction_no) AS frequency,
         SUM(line_total) AS monetary
  FROM sales WHERE customer_no IS NOT NULL AND is_cancellation=0
  GROUP BY customer_no),
scored AS (
  SELECT *, NTILE(4) OVER (ORDER BY recency_days DESC) AS r,
            NTILE(4) OVER (ORDER BY frequency)         AS f,
            NTILE(4) OVER (ORDER BY monetary)          AS m
  FROM base)
SELECT CASE WHEN r>=3 AND f>=3 AND m>=3 THEN 'Champions'
            WHEN r>=3 AND f<=2          THEN 'Recent / new'
            WHEN r<=2 AND f>=3 AND m>=3 THEN 'At risk (high value)'
            WHEN r=1  AND f<=2          THEN 'Lost'
            ELSE 'Needs attention' END AS segment,
       COUNT(*) AS customers, ROUND(SUM(monetary)) AS revenue
FROM scored GROUP BY 1 ORDER BY revenue DESC;
```

**Result**

| Segment | Customers | Net revenue |
|---|---|---|
| Champions | 1,412 | 44,311,871 |
| At risk (high value) | 537 | 7,920,196 |
| Needs attention | 1,057 | 3,559,456 |
| Lost | 1,004 | 2,696,665 |
| Recent / new | 707 | 2,450,284 |

**What it means:** Champions (1,412 customers) bring in most of the revenue. The 537 high-value customers flagged 'at risk' have spent about 7.9M but have not bought recently, so they are the best target for a re-engagement campaign.

## 8. Products with the highest return rates
**Business question:** Which products are returned most often?

```sql
SELECT product_name,
       SUM(CASE WHEN is_cancellation=0 THEN quantity END)  AS units_sold,
       -SUM(CASE WHEN is_cancellation=1 THEN quantity END) AS units_returned,
       ROUND(100.0*-SUM(CASE WHEN is_cancellation=1 THEN quantity END) /
             SUM(CASE WHEN is_cancellation=0 THEN quantity END),1) AS return_pct
FROM sales GROUP BY product_no, product_name
HAVING units_sold >= 500 AND units_returned > 0
ORDER BY return_pct DESC LIMIT 8;
```

**Result**

| Product | Units sold | Units returned | Return % |
|---|---|---|---|
| Rotating Silver Angels T-Light Hldr | 9,471 | 9,367 | 98.9 |
| Pantry Chopping Board | 1,154 | 946 | 82.0 |
| Tea Time Party Bunting | 2,578 | 1,424 | 55.2 |
| Flowers Chandelier T-Light Holder | 1,059 | 483 | 45.6 |
| Herb Marker Basil | 3,423 | 1,527 | 44.6 |
| Ivory Chandelier T-Light Holder | 753 | 336 | 44.6 |
| Mirror Mosaic T-Light Holder | 1,622 | 720 | 44.4 |
| Office Mug Warmer Pink | 565 | 250 | 44.2 |

**What it means:** Several products are returned at 44–99% of units sold. These should be checked for quality, description, or packaging problems, or for bulk orders that were later cancelled.

## Recommendations
1. Keep top sellers stocked ahead of the September–November peak.
2. Run a re-engagement campaign for the at-risk, high-value customers.
3. Offer one-time buyers an incentive to place a second order.
4. Investigate the high-return products before reordering them.
5. Test marketing outside the UK to reduce dependence on one market.
