# Data Analytics — Level 1, Task 2: Customer Segmentation Analysis

## Objective
Apply clustering to segment an e-commerce company's customer base into distinct groups based on
purchasing behaviour, enabling targeted marketing strategies.

## Tech Stack
Python, pandas, scikit-learn (KMeans), matplotlib, seaborn, Jupyter Notebook

## Files
- `Customer_Segmentation.ipynb` — full, executed notebook with RFM feature engineering,
  clustering, cluster profiling, and marketing recommendations
- `online_retail_transactions.csv` — order-level transaction dataset used to build RFM features

## What's covered
- Data loading, structure inspection, and handling of missing/invalid rows
- Descriptive statistics: average order value, order frequency, lifetime value
- Feature selection: RFM (Recency, Frequency, Monetary) analysis, with reasoning for the choice
- Standardisation via `StandardScaler` prior to clustering
- Elbow Method to determine optimal K
- K-Means clustering (K=4)
- Cluster visualisation (Recency vs. Monetary, Frequency vs. Monetary scatter plots)
- Cluster profiling: mean R/F/M values and customer count per cluster
- Marketing-action recommendations tailored to each segment (Champions, Loyal, At-risk,
  Low-value/one-time)

## How to run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Customer_Segmentation.ipynb
```
Or open directly — the notebook is already fully executed with all outputs saved.

## Note on data
The transaction dataset is synthetically generated (same underlying generator as the EDA Retail
Sales task) to include realistic repeat-purchase behaviour across ~900 customers over 2 years,
which is what makes meaningful RFM segmentation possible. The RFM + K-Means pipeline itself is
standard and applies directly to real-world datasets such as the UCI "Online Retail" dataset.
