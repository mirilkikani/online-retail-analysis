# Online Retail Sales Analysis (Dec 2009 - Nov 2011)

Analysis of two years of transactions from a UK-based online gift retailer, using **Python, DuckDB (SQL), pandas and matplotlib**.

## Question
How does revenue develop over the year, and what drives the peaks?

## Data
- **Source:** Online Retail II dataset (UCI Machine Learning Repository)
- **Period:** 1 Dec 2009 - 9 Dec 2011
- **After cleaning:** 776,577 rows. Cancelled invoices, returns (quantity <= 0), zero prices and rows without a customer ID were removed.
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

## Project structure
- `notebooks/` - data cleaning, exploration, segmentation and retention notebooks
- `images/` - saved charts
- `data/` - not included (download the dataset from UCI)

## Tools
Python, DuckDB, SQL, pandas, matplotlib, Jupyter
