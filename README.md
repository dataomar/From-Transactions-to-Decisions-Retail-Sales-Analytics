# From-Transactions-to-Decisions-Retail-Sales-Analytics
# Retail Sales Performance Dashboard (SQL)

**Data:** `Sales_Transaction_v_4a.csv` — 536,350 transaction lines, 3,768 products, 38 countries, 1 Dec 2018 – 9 Dec 2019.
**Tools:** SQL (SQLite), Python (loading only), HTML dashboard.

## Why I built this dashboard
Sales data sat in one large transaction table, so nobody could quickly see what drives revenue, who the key customers are, or where money is lost. I used SQL to turn it into a single view the business can act on.

## Business problem
Revenue is concentrated and unmonitored:
- The top 20% of customers generate **72%** of net revenue.
- **33%** of customers bought only once.
- Returns/cancellations remove about **2%** of gross sales, and a handful of products are returned at very high rates.
- About 83% of revenue comes from one country (UK).

## Benefits
- Focus stock and marketing on top-selling products.
- Protect high-value customers who are going quiet (537 "at risk" customers worth ~7.9M).
- Run win-back campaigns for one-time buyers.
- Investigate high-return products (quality, description or packaging issues).
- One shared source of truth for the team.

## Data cleaning (sql/01_load_and_clean.sql)
| Issue | Action |
|---|---|
| 5,200 exact duplicate rows | removed with `SELECT DISTINCT` |
| 8,548 cancellations (`TransactionNo` starts with `C`, negative qty) | flagged `is_cancellation`; net revenue = sales − cancellations |
| 55 rows with no `CustomerNo` | kept for revenue, excluded from customer analysis |
| Two 70k+ unit orders cancelled same day at different prices | excluded as data-entry outliers (4 rows) |
| Dates stored as text `M/D/YYYY` | converted to ISO dates |

## SQL skills shown
CTEs, window functions (`LAG`, `NTILE`), `CASE` segmentation, conditional aggregation, subqueries, date handling, indexes, data-quality checks.

## Run it
```bash
pip install pandas
python load_data.py          # builds data/processed/retail.db
sqlite3 data/processed/retail.db < sql/02_analysis.sql
```
Open `retail_dashboard.html` for the dashboard.

## Caveats
- December 2019 is partial (ends 9 Dec), so the Dec drop is not a real decline.
- The file doesn't state a currency, so amounts are shown unitless.
