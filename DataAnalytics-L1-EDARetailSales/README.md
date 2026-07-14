# Data Analytics - Level 1, Task 1: EDA on Retail Sales Data

## Objective
Perform a thorough Exploratory Data Analysis on a retail sales dataset to uncover patterns,
customer behaviour trends, and actionable business insights.

## Tech Stack
Python, pandas, matplotlib, seaborn, Jupyter Notebook

## Files
- `EDA_Retail_Sales.ipynb` - full, executed notebook with all analysis, visualisations, and
  written observations
- `retail_sales.csv` - dataset used (order-level transaction log, 3,000 orders, 2023 - 2024,
  ~900 customers, 5 product categories, 5 regions)

## What's covered
- Initial inspection: shape, dtypes, null-value check
- Descriptive statistics (mean, median, mode, std) for all numeric columns
- Monthly and quarterly sales trend line/bar charts
- Customer demographics: age-group distribution and gender breakdown
- Product analysis: top 10 best-selling products, revenue by category
- Correlation heatmap across numeric features
- Additional insight: sales by region and payment method
- Written markdown observations after every chart
- Conclusion with 3 specific, actionable business recommendations

## How to run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook EDA_Retail_Sales.ipynb
```
Or open directly - the notebook is already fully executed with all outputs saved.

## Note on data
The dataset used here is synthetically generated to closely mimic a real-world retail sales
export (realistic seasonality, category mix, regional spread, and a small amount of natural
missingness), since it was built for demonstration/learning purposes within the time available
for this internship task. The analysis techniques and code are directly applicable to any real
retail sales dataset (e.g. Kaggle's "Superstore Sales" dataset) with only column-name changes.
