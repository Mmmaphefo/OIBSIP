# Data Analytics — Level 1, Task 3: Cleaning Data

## Objective
Take a deliberately messy dataset and systematically transform it into a clean, analysis-ready
dataset, documenting every decision along the way.

## Tech Stack
Python, pandas, numpy, Jupyter Notebook

## Files
- `Cleaning_Data.ipynb` — full, executed notebook with all cleaning steps and justifications
- `messy_customer_data.csv` — the raw, intentionally messy input dataset
- `cleaned_customer_data.csv` — the final cleaned output (produced by running the notebook)

## What's covered
- Data quality report: nulls per column, duplicate count, dtype issues, value-range anomalies
- Duplicate row removal
- Standardisation of inconsistent categorical text (`gender`, `country` casing/variants)
- Mixed date-format parsing (`signup_date` had 4 different string formats)
- Missing data handling — median imputation for skewed numeric fields, mode imputation for
  categorical fields, explicit placeholder for unrecoverable identifier-like fields — each
  choice justified in a markdown cell
- Outlier detection and handling using the IQR method (capping invalid ages and extreme
  purchase amounts rather than deleting rows)
- Data type correction (ids as string, dates as datetime, monetary values as float)
- Before-vs-after summary table (row count, duplicate count, null counts, category cardinality)
- Cleaned dataset exported to a new CSV

## How to run
```bash
pip install pandas numpy jupyter
jupyter notebook Cleaning_Data.ipynb
```
Or open directly — the notebook is already fully executed with all outputs saved.

## Note on data
`messy_customer_data.csv` was synthetically generated with realistic, intentional "mess"
(inconsistent casing, mixed date formats, duplicates, invalid ages, extreme/negative purchase
amounts) so that every cleaning technique required by the task checklist has a genuine issue to
fix. The cleaning logic itself is written generically and applies the same way to real messy
exports (e.g. the Kaggle "Titanic" or "Housing" practice datasets).
