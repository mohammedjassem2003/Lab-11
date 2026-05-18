# ARTI308 – Lab 11: K-Means Clustering (Customer Segmentation)

## Overview

This lab covers **K-Means Clustering** for unsupervised customer segmentation applied to two datasets.

---

## Part 1: Mall Customers (Lab Notebook)

**Dataset:** mall_customers.csv | **Rows:** 200 | **Features used:** Annual Income, Spending Score  
**Problem Type:** Unsupervised Learning – Clustering

### Pipeline
1. Load data → EDA (histograms, scatter plot)
2. Select 2 features: Annual Income & Spending Score
3. StandardScaler → fit_transform
4. K=5 initial model → visualize centroids
5. Visual method → Compare K=2–7 subplots
6. Elbow method (K=1–10) → Silhouette scores (K=2–10)
7. Final model K=5 → cluster interpretation

### Key Finding
K=5 gives 5 clear and visually distinct customer segments based on income and spending behaviour.

---

## Part 2: Credit Card Customers (Assignment)

**Dataset:** CC_GENERAL.csv | **Rows:** 8,950 | **Features:** 17 behavioral columns  
**Problem Type:** Unsupervised Learning – Clustering

### Data Cleaning
- Dropped `CUST_ID` (non-behavioral identifier)
- `CREDIT_LIMIT`: 1 missing → mean imputation
- `MINIMUM_PAYMENTS`: 313 missing → mean imputation

### Results

| K | Silhouette Score |
|---|-----------------|
| 2 | 0.2100 |
| **3** | **0.2506** ← chosen |
| 4 | 0.1976 |
| 5 | 0.1932 |

**Final K = 3**

### Cluster Descriptions
| Cluster | Label | Key Behaviour |
|---------|-------|---------------|
| 0 | Cash Advance Users | High balance, very high cash advance (~$3,870) |
| 1 | High Spenders | Very high purchases (~$4,269), low cash advance |
| 2 | Low Activity | Low balance, low purchases, low cash advance |

---

## Repository Contents

| File | Description |
|---|---|
| `README.md` | This summary |
| `mall_customers.csv` | Mall customers dataset |
| `CC_GENERAL.csv` | Credit card customers dataset |
| `01-Customer_Segmentation_with_K-Means_Solved.ipynb` | Lab notebook |
| `02-Credit_Card_Customer_Segmentation_Assignment_Solved.ipynb` | Assignment notebook |
