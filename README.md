# OIBSIP
Oasis Infobyte Data Analytics Internship (OIBSIP) — Self-paced projects using Python, Excel, SQL, and Power BI.

## Internship Tasks
- ## Task 1 – Retail Sales EDA:** [Task1_Retail_Sales_EDA.ipynb](./Task1_Retail_Sales_EDA.ipynb) – Data integrity checks, trend/demographic/category analysis, and peak order review.
- 
- ## Task 2 – Customer Segmentation Analysis:** [Task2_Customer_Segmentation.ipynb](./Task2_Customer_Segmentation.ipynb) – RFM feature engineering, `StandardScaler`, and K-Means clustering (`K = 4`) across 4,338 customers (`Regular`, `At-Risk`, `VIP / Wholesale`, `Loyal High-Value`).
- ** Task 2 Notes & Limitations
- **Outlier sensitivity:** Standardizing raw RFM without `log1p` leaves extreme invoices pulling centroids (e.g., 13 customers in Cluster 2).
- **Outputs:** Exported `Customer_Segments_RFM.csv` (if uploaded separately) and verify Elbow/scatter/bar visualizations are saved in notebook outputs.
- 
- ## Task 3 – Data Cleaning:** [Task3_Data_Cleaning.ipynb](./Task3_Data_Cleaning.ipynb) – Cleaned `sales_data.csv` (50,000 rows) by filling missing `customer_id` (1,844 → `"Unknown"`) and `discount` (2,583 → `0.0`), converting `date` to `datetime`, checking outliers with IQR (kept 2,536 valid 30% discounts), and flagging 200 unknown store records (`S999`) in a new `unknown_store` column. Exported as `sales_data_clean.csv`.

- ## Task 4 – Play Store Analysis:** [Task4_PlayStore_Analysis.ipynb](./Task4_PlayStore_Analysis.ipynb) – Cleaned and analyzed Google Play Store app data by removing 483 exact duplicates, filtering out invalid rows (`Installs == "Free"`), deduplicating by `App` (keeping highest `Reviews` → 9,659 unique apps), and preserving missing `Rating` and `Size_MB` values. Includes category counts, average ratings, rating distribution, and sentiment analysis.
