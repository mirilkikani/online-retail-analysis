# Online Retail Sales Analysis (Dec 2009 - Nov 2011)

Analysis of two years of transactions from a UK-based online gift retailer, using **Python, DuckDB (SQL), pandas and matplotlib**.

## Question
How does revenue develop over the year, and what drives the peaks?

## Data
- **Source:** Online Retail II (Daqing Chen), UCI Machine Learning Repository, licence CC BY 4.0: https://archive.ics.uci.edu/dataset/502/online+retail+ii
- **Raw data:** 1,067,371 rows, 1 Dec 2009 - 9 Dec 2011. The raw data is not included in this repo.
- **Cleaning (in DuckDB/SQL):** removed duplicate rows (34,335), cancelled invoices (19,494), returns with quantity <= 0 (22,950), zero prices (6,207), rows without a customer ID (243,007) and non-product stock codes such as postage and fees. One row can have several problems, so these counts overlap.
- **After cleaning:** 776,577 rows (72.8%), 5,852 customers, 36,594 orders, 4,619 products, 41 countries, GBP 17.07M revenue.
- December 2011 is left out of the monthly analysis because the data ends on 9 December.

## Findings
1. **Strong seasonality.** Revenue climbs from September and peaks in November in both years (£1.16M in Nov 2010, £1.14M in Nov 2011). September to November bring in about 36-37% of yearly revenue.
2. **No growth year on year.** Dec 2010 - Nov 2011 revenue was £8.23M vs £8.33M the year before (-1.3%).
3. **Peaks come from more customers, not bigger spending.** Active customers more than double from February to November 2011 (757 to 1,660), while revenue per customer stays between about £530 and £760.
4. **December drops sharply.** Revenue halves from November to December 2010, which suggests Christmas orders are placed in October and November.

![Monthly revenue 2010 vs 2011](images/revenue_2010_vs_2011.png)

<!-- START-ANALYSIS -->
## Findings: countries, products, customer segments and retention

**Countries and products**
1. **The UK dominates.** The United Kingdom brings 84% of revenue. The next largest markets are EIRE (3.4%), Netherlands (3.2%), Germany (2.2%).
2. **Revenue is spread across many products.** The top 10 products make up 8.1% of revenue. The best seller is "Regency Cakestand 3 Tier" (GBP 277,656).

![Revenue by country](images/revenue_by_country.png)
![Top products](images/top_products.png)

**Customer segments (RFM)**

Customers were scored from 1 to 5 on how recently (R), how often (F) and how much (M) they bought. The six segments are built from the recency and frequency scores: Champions (recent and frequent), Loyal, Recent (new or returning, few orders), Needs attention, At risk (frequent, but not recently) and Hibernating (not recent, few orders).

3. **A small group drives a large part of revenue.** Champions are 25.1% of customers and 69.1% of revenue.
4. **Customers worth winning back.** "At risk" customers (bought often, but not recently) are 14.2% of customers and 9.4% of revenue. Hibernating customers are 25.8% of customers and 3.6% of revenue.

![RFM segments](images/rfm_segments.png)

**Retention**

Customers were grouped by the month of their first purchase (cohorts).

5. **Many customers do not return soon after their first purchase.** On average 23% of customers order again in the next month, 25% three months later, 22% after six months and 23% after twelve months.

![Cohort retention](images/cohort_retention.png)
![Average retention curve](images/retention_curve.png)

**What a business could do with this:** protect the Champions with loyalty offers, run win-back campaigns for the "At risk" group, and focus on getting first-time buyers to order a second time soon after their first order.
<!-- END-ANALYSIS -->

## RFM segments at a glance
Snapshot date: 10 Dec 2011. Rules (R = recency score, F = frequency score, 1-5 each): Champions R >= 4 and F >= 4; Loyal R >= 3 and F >= 3; Recent R >= 4; At risk R <= 2 and F >= 3; Hibernating R <= 2; all others are Needs attention.

| Segment | Customers | % of customers | % of revenue | Avg. orders | Avg. days since last order |
|---|---|---|---|---|---|
| Champions | 1,470 | 25.1 | 69.1 | 15.6 | 20.5 |
| Loyal | 1,211 | 20.7 | 14.4 | 5.4 | 79.1 |
| Recent | 450 | 7.7 | 2.4 | 1.5 | 27.7 |
| Needs attention | 380 | 6.5 | 1.2 | 1.4 | 106.1 |
| At risk | 830 | 14.2 | 9.4 | 5.0 | 365.6 |
| Hibernating | 1,511 | 25.8 | 3.6 | 1.2 | 458.3 |

## Limitations
- Customers whose first order is in December 2009 may have bought before the data starts, so this cohort is not purely new customers.
- December 2011 is excluded because the data ends on 9 December.
- Rows without a customer ID (22.8% of the raw data) cannot be used for customer analysis (RFM, retention).
- The findings are descriptive, not causal: the data shows what happened, not why.

## Project structure
- `notebooks/` - data cleaning, exploration, segmentation and retention notebooks
- `images/` - saved charts
- `data/` - not included (download the dataset from UCI)

## Tools
Python, DuckDB, SQL, pandas, matplotlib, Jupyter

## What went wrong

- **Messy raw data.** Of 1,067,371 rows, 22.8% had no customer ID and 3.2% were duplicates. After cleaning, 776,577 rows (72.8%) remained.
- **Incomplete last month.** The data ends on 9 December 2011, so I left December 2011 out of the monthly comparison.
- **Still weak:** rows without a customer ID are excluded, so the results do not cover all sales.
