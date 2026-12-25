# E-Commerce Sales Analysis (Countries & Revenue)

End-to-end exploratory sales analysis following the 6-phase Google Data Analytics framework (**Ask, Prepare, Process, Analyze, Share, Act**) using **WPS Office (PivotTables & PivotChart)**.

## Objective
Identify which countries generate the highest revenue and visualize international markets clearly without the scale of the United Kingdom hiding smaller regions.

## Data Preparation & Cleaning (`Process`)
- Kept raw/backup data intact and worked on a cleaned working copy (`clean_data`).
- Filtered out invalid records (`Quantity <= 0` and `UnitPrice <= 0`) while keeping full rows intact to preserve transaction integrity.
- Built a PivotTable using absolute range references (`data!$A$1:$I$541910`) with `Country` in **Rows** and `Sum of TotalPrice` in **Values**, sorted **Largest to Smallest**.

## Key Findings (`Analyze`)
- **Dominant Market:** **United Kingdom** accounts for the vast majority of revenue (~`9.00M`).
- **Top International Markets (excl. UK):**
  1. **Netherlands** — ~`285.4K`
  2. **EIRE** — ~`283.5K`
  3. **Germany** — ~`228.9K`
  4. **France** — ~`209.7K`
  5. **Australia** — ~`138.5K`
- **Sharp Drop-off:** Revenue drops steeply after Australia (e.g., Spain is ~`61.6K`).

## Visualization (`Share`)
In the initial chart, the UK’s scale compressed all other countries. Temporarily hiding the UK in the PivotChart made cross-country comparisons readable.

![Top Countries Excluding UK](images/top10_countries_excl_uk.png)

## Recommendations (`Act`)
- **Protect the core:** Prioritize stock availability, fulfillment SLAs, and retention campaigns in the UK.
- **Scale top EU/APAC markets:** Test localized promotions and ad spend in the Netherlands, Ireland (EIRE), Germany, France, and Australia.
- **Next iteration:** Validate returns/refunds separately, analyze revenue by `Description` (top products) and `InvoiceDate` (monthly trend), and replicate aggregations in SQL.
