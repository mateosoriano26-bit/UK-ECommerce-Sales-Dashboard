# UK E-Commerce Sales Dashboard

An end-to-end analysis of 536,350 e-commerce sales transactions: cleaned and analyzed in **Python (pandas)** and presented in an interactive **Tableau** dashboard.

![UK E-Commerce Sales Dashboard](dashboard/dashboard.png)

## Project Overview

**Goal:** organize, clean, analyze, and present clear patterns and business insights from a raw sales transaction dataset.

**Headline result:** the business generated **$60.28M in net revenue** over about a year. It is heavily UK-centric, grew sharply in the autumn of 2019, and loses 4.27% of gross sales to returns.

## Business Questions

The dashboard is built to answer:

1. **How is the business performing overall?** Gross sales, returns, net revenue, return rate, and average order value.
2. **Where do customers and revenue come from?** Customer count by country, plus the top 3 customers in each country.
3. **Which products drive revenue?** The top 10 products by net revenue, compared with the top-10 average.
4. **How do sales change over time?** Monthly net revenue trend.

## Key Metrics

| Metric | Value |
|---|---|
| Gross Sales | $62,965,974.34 |
| Returns | $2,685,950.08 |
| **Net Revenue** | **$60,280,024.26** |
| Return Rate | 4.27% |
| Average Order Value (mean) | $3,181.71 |
| Average Order Value (median) | $1,717 |

AOV is calculated over 19,790 sales orders. The mean is well above the median because a small number of very large orders pull it up.

## Key Findings

- **The UK dominates.** It accounts for about **91% of known customers** (4,324 of 4,738) and about **83% of net revenue**. The Netherlands is a distant #2 at about $2.15M, and nearly all of that comes from a single customer (No. 14646, about $2.1M).
- **Revenue accelerated in the autumn.** Monthly net revenue sat around $3.3M to $4.6M from January to August 2019, then climbed to **$6.5M in September, $7.0M in October, and a peak of $7.75M in November**.
- **Product revenue is spread out.** The top 10 products together bring in about $3.9M, only about **6% of net revenue**, with a top-10 average of about $388K per product. The #1 product is the Popcorn Holder ($583K).
- **Top customers are very valuable.** In the UK, the top three customers (18102, 17450, 14298) each generated between about $634K and $897K.
- **Returns are material.** Returns cancel out 4.27% of gross sales. Excluding four extreme order rows (see below), the rate is **2.20%**.

## Tools

- **Python:** pandas for cleaning, validation, and analysis (Jupyter notebook)
- **Tableau Desktop:** calculated fields, a choropleth map, viz-in-tooltip, and the final dashboard

## Data

- **Source:** Kaggle, *Sales Transaction v.4a* (CSV)
- **Size:** 536,350 rows × 8 columns
- **Columns:** TransactionNo, Date, ProductNo, ProductName, Price, Quantity, CustomerNo, Country
- **Coverage:** Dec 1, 2018 to Dec 9, 2019, 38 countries, 23,204 distinct transactions, 3,768 products, 4,738 known customers

The raw and cleaned CSVs are **not stored in this repo** because of their size. See [`data/README.md`](data/README.md) for how to download the dataset.

## Data Cleaning and Decisions

Every decision below was made after checking the data, and each one is documented in the notebook.

| Issue | Decision | Reasoning |
|---|---|---|
| **5,200 exact-duplicate rows** | **Kept** | Rows are order line items, and there is no line-number field to tell a true duplicate from a repeat purchase. They are only about 0.27% of net revenue (about $163K), so the risk of dropping real sales outweighed the benefit. |
| **55 missing `CustomerNo` values** (stored as the text "NA", all UK rows) | Replaced with `"Unknown"` | Keeps the sales in all revenue totals without inventing a customer. |
| **`CustomerNo` stored as a decimal** (e.g. `17490.0`) | Converted to text with the decimal removed | IDs are identifiers, not numbers to calculate with. |
| **Inconsistent country names** | Renamed `EIRE` to Ireland and `RSA` to South Africa | So the countries map correctly in Tableau. |
| **Dates stored as text** | Converted to a real date type | Needed for the monthly trend. |
| **Cancellations** (transaction numbers starting with "C", negative quantities, 8,585 rows) | **Kept** | They are real returns. Revenue is Price × Quantity, so cancellations reduce net revenue and feed the Returns and Return Rate KPIs. |

**Validation:** the headline numbers were cross-checked between pandas and Tableau and matched.

## Limitations and Caveats

- **December 2019 is a partial month.** The data ends on Dec 9, so the drop at the end of the trend chart is not a real decline. The dashboard flags this on the chart.
- **Two extreme order pairs distort returns.** Orders 581483 and 541431 are very large orders (about 81K and 74K units) that were later cancelled. They are kept in the data and in the headline KPIs, but they inflate the return rate (4.27% vs 2.20% without them). The Paper Craft Little Birdie product is **excluded from the Top 10 Products chart only**, because it would otherwise rank #3 with zero net units sold.
- **Some countries can't be mapped.** `Unspecified`, `European Community`, and `Channel Islands` (about 0.2% of rows) have no matching map location, so they appear as "2 unknown" on the map.
- **Revenue is calculated, not provided.** Revenue = Price × Quantity, and no costs are in the dataset, so this is revenue analysis, not profit analysis.

## Repository Structure

```
.
├── dashboard/
│   ├── UK_Ecommerce_Dashboard.twb          # Tableau workbook
│   └── dashboard.png      # Dashboard screenshot
├── data/
│   └── README.md          # How to download the dataset
├── notebooks/
│   └── 01_cleaning_and_analysis.ipynb
└── README.md
```

## How to Reproduce

1. Download the dataset from Kaggle (see [`data/README.md`](data/README.md)).
2. Place the CSV at `data/raw/sales_transaction.csv`.
3. Open `notebooks/01_cleaning_and_analysis.ipynb` and run all cells. This writes the cleaned file to `data/clean/sales_clean.csv`.
4. Open the Tableau workbook in `dashboard/` and, if prompted, point it to the cleaned CSV.

Requires Python 3 with `pandas` and Jupyter.
