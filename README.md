# OIBSIP
Oasis Infobyte Data Analytics Internship (OIBSIP) — Self-paced projects using Python, Excel, SQL, and Power BI.

## Internship Tasks
- **Task 1 – Retail Sales EDA:** [Task1_Retail_Sales_EDA.ipynb](./Task1_Retail_Sales_EDA.ipynb) – Data integrity checks, trend/demographic/category analysis, and peak order review.
- **Task 2 – Customer Segmentation Analysis:** [Task2_Customer_Segmentation.ipynb](./Task2_Customer_Segmentation.ipynb) – RFM feature engineering, `StandardScaler`, and K-Means clustering (`K = 4`) across 4,338 customers (`Regular`, `At-Risk`, `VIP / Wholesale`, `Loyal High-Value`).
- **Task 3:** Coming soon

## Task 2 Notes & Limitations
- **Outlier sensitivity:** Standardizing raw RFM without `log1p` leaves extreme invoices pulling centroids (e.g., 13 customers in Cluster 2).
- **Outputs:** Exported `Customer_Segments_RFM.csv` (if uploaded separately) and verify Elbow/scatter/bar visualizations are saved in notebook outputs.
