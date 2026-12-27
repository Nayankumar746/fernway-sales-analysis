# Fernway Sales Analysis: Nayan Kumar

> Clean a messy sales export, find which regions and products are slipping, and build a one-page dashboard.

## The question

Sales export from the old system. Can you tell me which regions and products are slipping? 

## The data 

- <a href="C:\Users\nayan\Downloads\fernway-sales-messy.csv"</a>

## Data Cleaning Steps

| # | Issue | Fix | Records affected |
|---|---|---|---|
| 1 | Duplicate rows | Removed (812 → 800 rows) | 12 |
| 2 | Mixed date formats | Imported as text, converted with an Excel formula | `order_date` column |
| 3 | Blank quantity | Filled with 1 (business rule) | 13 |
| 4 | Quantity written as words | Replaced "one" with 1 and "two" with 2 | 7 and 2 |
| 5 | Blank region | Labelled "Unknown" | 21 |
| 6 | Inconsistent region casing | `PROPER(TRIM())` | 33 |
| 7 | Inconsistent category casing | `PROPER(TRIM())` | 101 |
| 8 | Extra spaces in category | `TRIM()` | 21 |
| 9 | Extra spaces in product | `TRIM()` | 29 |
| 10 | Prices stored as text with `$` | Removed `$` using Find and Replace | 35 |

## The assumptions

- **Blank Quantity:** Assumed as 1 unit for provisional revenue calculations.
- **Unknown Region:** Kept as `Unknown` rather than assigning an unverified region.
- **Revenue calculation:** Quantity × Unit Price.
- Missing quantities affect the estimated revenue by $655 under the assumption that each missing quantity represents one unit.

These assumptions should be reviewed before using the figures for actual business decisions.

## The findings

Based on the provisional revenue calculation:

1. **Total Revenue:** $70,507, including estimated revenue for missing quantities.
2. **Top Sales Channel:** Website generated the highest revenue at $34,429.
3. **Top Product Category:** Office generated the highest category revenue at $22,171.

## The dashboard

Add a screenshot of your Dashboard sheet as `dashboard.png` in this folder.

![Dashboard](dashboard.png)

## What I'd do next

- Analyze monthly sales trends to identify seasonal patterns and changes in customer demand.
- Investigate why some orders have missing quantities and why 21 records have an unknown region.

## Tools

Microsoft Excel · Data Cleaning · Data Validation · Pivot Tables · Pivot Charts · Sales Analysis · ChatGPT (formula guidance and data-quality checks).

---

Project inspired by Stanley Wang's [Data Analyst Roadmap](https://github.com/Stan-Wangg/data-analyst-roadmap/blob/main/README.md).

*Note: This is a practice project using generated data, not real customer transactions.*
