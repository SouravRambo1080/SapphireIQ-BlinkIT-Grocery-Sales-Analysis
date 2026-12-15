# 🛒 BlinkIT Grocery Sales Analysis (Python & Jupyter Notebook)

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn%20%26%20Matplotlib-Visualization-4C72B0)](https://seaborn.pydata.org/)
[![Internship](https://img.shields.io/badge/SapphireIQ-Data%20Science%20Internship-1D4ED8)](#internship-context)

An end-to-end **Retail & Grocery Sales Analytics** project built in **Jupyter Notebook** using **Python, Pandas, NumPy, Matplotlib, and Seaborn**. Developed for **Sapphire IQ**, this notebook audits data reliability, explores product and outlet performance across `8,523` grocery records, identifies key revenue drivers, and delivers practical recommendations for management.

> **Internship Context:** This project was developed as part of my **Data Science Internship at SapphireIQ** (Analyst: Ram), focusing on reproducible data cleaning, exploratory data analysis (EDA), and executive storytelling for technical and non-technical stakeholders.

---

## 📋 Table of Contents
- [Business Context & Objectives](#-business-context--objectives)
- [Executive KPI Snapshot](#-executive-kpi-snapshot)
- [Key Analytical Findings](#-key-analytical-findings)
- [Data Quality & Cleaning Summary](#-data-quality--cleaning-summary)
- [Actionable Recommendations](#-actionable-recommendations)
- [Repository Structure](#-repository-structure)
- [How to Run Locally](#-how-to-run-locally)

---

## 🎯 Business Context & Objectives

BlinkIT offers a wide range of daily-use grocery and household products across multiple outlet formats, sizes, and city tiers. Management needs a structured, data-backed view of what is driving sales, where data quality gaps exist, and where commercial performance can be improved.

The Jupyter Notebook is organized around the **4 core project objectives (16 tasks)**:

| Objective | Focus Area | Tasks Covered |
| :--- | :--- | :--- |
| **Objective 1** | **Understand the Business & Sales Performance** | Product catalog (`1.1`), outlet footprint (`1.2`), overall sales metrics (`1.3`), and customer ratings (`1.4`). |
| **Objective 2** | **Ensure Data Reliability** | Missing weight imputation (`2.1`), duplicate & SKU consistency checks (`2.2`), outlier/anomaly flags (`2.3`), and label standardization (`2.4`). |
| **Objective 3** | **Identify Sales Drivers** | Category & fat-content sales (`3.1`), outlet format/size/tier performance (`3.2`), feature correlations (`3.3`), and top vs. bottom segment comparisons (`3.4`). |
| **Objective 4** | **Support Management Decisions** | Top revenue SKUs (`4.1`), top outlets & locations (`4.2`), underperforming segments & data gaps (`4.3`), and practical action items (`4.4`). |

---

## 📊 Executive KPI Snapshot

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Sales** | **1,201,681.49** | Across `8,523` item-outlet records |
| **Average Sales per Record** | **140.99** | Median: `143.01` \| Std Dev: `62.28` \| Range: `31.29` – `266.89` |
| **Average Customer Rating** | **3.97 / 5.00** | Median: `4.00` \| Std Dev: `0.61` \| Range: `1.00` – `5.00` |
| **Unique SKUs (`Item Identifier`)** | **1,559** | Spanning `16` product categories (`FD`, `DR`, `NC`) |
| **Active Outlets (`Outlet Identifier`)** | **10** | Across `4` outlet types, `3` size tiers, and `3` location tiers (`2011`–`2022`) |

---

## 🔍 Key Analytical Findings

1. **Top Product Categories:** **Fruits and Vegetables** (`178,124.08` | `14.82%` share) and **Snack Foods** (`175,433.92` | `14.60%` share) drive nearly **30%** of total sales, followed by **Household** (`11.32%`), **Frozen Foods** (`9.87%`), and **Dairy** (`8.43%`). **Seafood** (`0.76%`) and **Breakfast** (`1.30%`) contribute the least.
2. **Fat Content Split:** After standardizing `LF`, `low fat`, and `reg`, **Low Fat** products account for **64.60%** of total sales (`776,319.69` across `5,517` records) vs. **35.40%** for **Regular** (`425,361.80` across `3,006` records).
3. **Dominant Outlet Format & Location:** **Supermarket Type1** generates **65.54%** of total revenue (`787,549.89`), **Medium** size outlets lead size segments (`42.27%`), and **Tier 3** locations lead location tiers (`39.29%`). Top individual outlets are **OUT035** (`133,103.91`) and **OUT046** (`132,113.37`), while **OUT019** (`73,807.58`) and **OUT010** (`78,131.57`) generate the lowest total sales.
4. **Weak Linear Feature Correlations:** Simple linear correlations with record-level `Sales` are near zero (`Item Weight`: `r = 0.027`, `Rating`: `r = 0.011`, `Item Visibility`: `r = -0.001`, `Outlet Age`: `r = 0.001`), showing that overall volume is governed by category assortment and store format rather than individual item weight or shelf-visibility percentages.

---

## 🧹 Data Quality & Cleaning Summary (Objective 2)

- **Missing Values (`Item Weight`):** `1,463` missing rows (`17.17%`) were imputed hierarchically into `Item_Weight_Clean` using SKU-level mean (`Item Identifier`), then category mean (`Item Type`), and global median for the remaining `4` single-record SKUs—preserving `0` nulls without overwriting raw columns.
- **Duplicates & SKU Integrity:** `0` exact duplicate rows and `0` duplicate `(Item Identifier, Outlet Identifier)` keys; `0` SKUs had conflicting `Item Type` or `Item Weight` definitions.
- **Label Standardization:** Consolidated `5` raw `Item Fat Content` variants (`Low Fat`, `LF`, `low fat`, `Regular`, `reg`) into `Low Fat` and `Regular`.
- **Anomalies Flagged:** Identified `526` rows with `Item Visibility == 0.0` (`Zero_Visibility_Flag`) and documented `3` outlets (`OUT010`, `OUT017`, `OUT045`) that appear across multiple `Outlet Size` labels in the raw file.

---

## 💡 Actionable Recommendations

1. **Protect High-Velocity Core Categories:** Prioritize inventory availability and replenishment for **Fruits and Vegetables**, **Snack Foods**, **Household**, and **Low Fat** staples across **Supermarket Type1** stores.
2. **Remediate Catalog & Master Data Gaps:** Audit the `526` zero-visibility listings so active SKUs receive proper merchandising exposure, complete missing master weights for the `4` unmapped SKUs, and standardize `Outlet Size` master records for `OUT010`, `OUT017`, and `OUT045`.
3. **Targeted Assortment Pilots in Niche Categories & Smaller Outlets:** Test curated bundles and cross-promotions for **Breakfast** and **Seafood** and in smaller **Grocery Store** outlets (`OUT019`, `OUT010`) rather than relying solely on shelf-visibility increases.

---

## 📁 Repository Structure

```text
blinkit-grocery-sales-analysis/
├── BlinkIT_Grocery_Sales_Analysis.ipynb   # Complete Jupyter Notebook (Objectives 1–4)
├── BlinkIT Grocery Data.xlsx              # Source dataset (8,523 rows x 12 columns)
├── assets/                                # Exported Matplotlib/Seaborn charts for preview
├── README.md                              # Project documentation & executive summary
└── .gitignore                             # Python, Jupyter & OS ignore rules
```

---

## ⚙️ How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/blinkit-grocery-sales-analysis.git
   cd blinkit-grocery-sales-analysis
   ```
2. **Install required libraries:**
   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl jupyter
   ```
3. **Launch Jupyter Notebook & execute all cells:**
   ```bash
   jupyter notebook BlinkIT_Grocery_Sales_Analysis.ipynb
   ```
   In Jupyter, click **Kernel → Restart & Run All** to reproduce every table, validation check, and visualization from top to bottom.