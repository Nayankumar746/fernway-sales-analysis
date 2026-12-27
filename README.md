# Fernway Sales Analysis: Nayan Kumar

> Clean a messy sales export, find which regions and products are slipping, and build a one-page dashboard.

## The question

Sales export from the old system. Can you tell me which regions and products are slipping? 

## The data 

- <a href="C:\Users\nayan\Downloads\fernway-sales-messy.csv"</a>
  

## Data Cleaning Steps

I kept the `raw` sheet untouched and did all the cleaning in a copy named `clean`, using helper columns J to Q.

| Problem | The fix |
|---|---|
| **Duplicates** | Selected all columns → Data → Remove Duplicates. Removed **12** duplicate rows, leaving **800** orders. |
| **Mixed date formats** | Imported `order_date` as text and converted all formats into real dates in `clean_date` (J) using the formula below. |
| **Text prices** | **35** prices had a `$` sign. Created `clean_price` (K): `=VALUE(SUBSTITUTE(TRIM(H2),"$",""))` |
| **Blank quantity** | Filled **13** blanks with 1, based on the business rule. |
| **Quantity written as words** | Replaced "one" with 1 (**7** rows) and "two" with 2 (**2** rows). Created `clean_qty` (L): `=IF(G2="",1,VALUE(G2))` |
| **Category casing and spaces** | Created `clean_category` (M): `=PROPER(TRIM(E2))` |
| **Region casing and blanks** | Labelled **21** blank regions as "Unknown". Created `clean_region` (N): `=IF(TRIM(D2)="","Unknown",PROPER(TRIM(D2)))` |
| **Product spaces** | Removed extra spaces from **29** values in `clean_product` (O): `=TRIM(F2)` |
| **Revenue** | Created `revenue` (P), quantity times price: `=L2*K2` |
| **Fiscal quarter** | The financial year starts in July. Created `fy_quarter` (Q): `="Q"&(INT(MOD(MONTH(J2)-7,12)/3)+1)` |

### Date conversion formula

```
=LET(t,TRIM(B2),
 IF(ISNUMBER(FIND("/",t)),
   DATE(RIGHT(t,4), LEFT(t,FIND("/",t)-1),
        MID(t,FIND("/",t)+1,FIND("/",t,FIND("/",t)+1)-FIND("/",t)-1)),
 IF(ISNUMBER(FIND("-",t)),
   DATE(LEFT(t,4), MID(t,6,2), RIGHT(t,2)),
   DATE(RIGHT(t,4), (SEARCH(LEFT(t,3),"JanFebMarAprMayJunJulAugSepOctNovDec")+2)/3,
        MID(t,5,FIND(",",t)-5)))))
```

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
