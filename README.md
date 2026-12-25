# Bike Sales Dashboard (Excel)

<img width="1137" height="590" alt="image" src="https://github.com/user-attachments/assets/51874e37-c23f-43f9-ab07-09e2e7ec5ad0" />

Bike Sales Dashboard (Excel)

# Bike Sales Dashboard (Excel)

An end-to-end Excel data cleaning, exploratory analysis, and interactive dashboard project analyzing customer demographics and bike purchasing behavior across 1,000 unique records.

## Project Overview

This workbook transforms raw customer survey data into an interactive dashboard to uncover what drives bike purchases based on **income**, **gender**, **age bracket**, and **commute distance**.

### Workbook Structure

| Sheet | Description |
| :--- | :--- |
| `bike_buyers` | Raw dataset (1,026 customer records, 13 columns) |
| `Working sheet` | Cleaned & transformed dataset (1,000 unique records, 14 columns, AutoFilter enabled) |
| `Pivot table` | Summary Pivot Tables and charts analyzing key purchasing factors |
| `Dashboard` | Interactive **Bike Sale Dashboard** combining charts and 3 Excel slicers |

## Data Cleaning & Transformation

Applied on the `Working sheet`:
- **Removed duplicates:** Dropped 26 duplicate records (`1,026` → `1,000` unique entries).
- **Standardized categorical values:**
  - `Marital Status`: `M` → `Married`, `S` → `Single`
  - `Gender`: `F` → `Female`, `M` → `Male`
  - `Commute Distance`: `10+ Miles` → `More than 10 miles`
- **Formatted currency:** Rounded `Income` display from decimals (`$#,##0.00`) to whole dollars (`$#,##0`).
- **Feature engineering:** Added an `Age Bracket` column using nested `IF` logic:
  - `adolescent` (`< 31`)
  - `Middle Aged` (`31–54`)
  - `old` (`> 54`)

```excel
=IF(L2>54,"old",IF(L2>=31,"Middle Aged",IF(L2<31,"adolescent","Invalid")))
```

## Key Insights

Across **1,000 customers**, **481 (48.1%)** purchased a bike and **519 (51.9%)** did not.

- **Income & Gender:** Buyers have a higher average income (**$57,963**) than non-buyers (**$54,875**).
  - *Male:* $60,124 (Buyers) vs. $56,208 (Non-buyers) — Avg: $58,063
  - *Female:* $55,774 (Buyers) vs. $53,440 (Non-buyers) — Avg: $54,581
  - *Overall Average Income:* $56,360
- **Age Bracket:** Middle-aged customers (31–54) make up **70.1%** of the dataset and show the highest purchase rate (**54.6%**, 383/701), compared to under 31 (**35.5%**, 39/110) and over 54 (**31.2%**, 59/189).
- **Commute Distance:** Shorter commutes strongly correlate with bike purchases, while long commutes see much lower adoption:
  - `0–1 Miles`: **54.6%** purchased (200/366)
  - `1–2 Miles`: **45.6%** purchased (77/169)
  - `2–5 Miles`: **58.6%** purchased (95/162)
  - `5–10 Miles`: **39.6%** purchased (76/192)
  - `More than 10 miles`: **29.7%** purchased (33/111)

## Visualizations & Dashboard

1. **Average Income per Purchase** (Bar Chart) — Compares average income of buyers vs. non-buyers by gender.
2. **Bikes Bought by Age Bracket** (Line Chart) — Tracks purchase vs. non-purchase counts across age groups.
3. **Customer Commute** (Line Chart) — Shows bike purchasing volume across commute distances.
4. **Interactive Slicers** — 3 Excel slicers on the `Dashboard` sheet to dynamically filter all visuals (requires Excel 2010 or later).

## Tools Used

- **Microsoft Excel** — Data cleaning, formulas (`IF`), Pivot Tables, charts, and slicers.

## How to Use

1. Download the `.xlsx` file from this repository.
2. Open it in **Microsoft Excel** (2010 or later recommended for slicer interactivity).
3. Navigate to the `Dashboard` sheet and use the slicers to explore customer segments.
