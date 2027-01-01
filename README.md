# The Gucci Price Gap: Who does it really reward?
**By Shreya Mukherjee, 2026**

South Korea charges about 20% more than Europe for the same Gucci products, but Korean taxes cancel that gap for resellers who declare their goods.

![Price gap by category](chart_gap_by_category.png)

**Read the findings:** [one_pager.pdf](one_pager.pdf)

## Tools
SQL (SQLite) · Python (pandas, SciPy, matplotlib) · Excel

## Files
| File | What it does |
|---|---|
| `01_load_data.ipynb` | Downloads 2023 Gucci price lists for 5 countries and builds a SQL database |
| `02_sql.ipynb` | Matches products across countries and compares gaps with SQL |
| `03_analysis.ipynb` | Cleans categories and charts the gaps in pandas |
| `04_test.ipynb` | Tests whether the gaps are real (Wilcoxon, Mann-Whitney) |
| `Gucci_price_gap_dashboard.xlsx` | My 2026 price check and a reseller profit calculator |

## Data
2023 prices: [DataBoutique on Hugging Face](https://huggingface.co/DBQ), not included here. Run `01_load_data.ipynb` to download them.

2026 prices: collected by me from Gucci's websites on 21 December 2026.
