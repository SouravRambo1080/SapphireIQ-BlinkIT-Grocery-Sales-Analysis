# 🛒 BlinkIT Grocery Sales Analysis (Python & Jupyter Notebook)

[![Python](https://img.shields.io/badge/Python-3.11+-1D4ED8)](#repository-structure)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F59E0B)](#repository-structure)
[![Domain](https://img.shields.io/badge/Domain-Retail%20%26%20Grocery%20Analytics-15803D)](#business-context--objectives)
[![Internship](https://img.shields.io/badge/SapphireIQ-Data%20Analytics%20Project-7C3AED)](#project-overview)

An end-to-end **Retail & Grocery Sales Analytics** project for **BlinkIT** built in **Jupyter Notebook** using **Python, Pandas, NumPy, Matplotlib, Seaborn, and `ipywidgets`**. The notebook audits data reliability, explores product/outlet/location performance across `8,523` records, provides an interactive KPI scorecard and chart dashboard, and delivers actionable management recommendations.

> **Project Context:** Developed as part of Ram's **Data Analytics** work at **Sapphire IQ** (`BlinkIT Grocery Sales Analysis` brief), turning raw grocery sales records into clear, decision-ready insights for technical and non-technical stakeholders.

---

## 📋 Table of Contents
- [Executive KPI Snapshot](#-executive-kpi-snapshot)
- [Business Context & Objectives](#-business-context--objectives)
- [Summary of Key Findings](#-summary-of-key-findings)
- [Documentation Suite](#-documentation-suite)
- [Repository Structure](#-repository-structure)
- [How to Run](#-how-to-run)

---

## 📊 Executive KPI Snapshot

| Metric | Value | Context |
| :--- | :---: | :--- |
| **Total Sales** | **1,201,681.49** | Across `8,523` item-outlet records (`12` raw columns) |
| **Average / Median Sales** | **140.99 / 143.01** | Std Dev: `62.28` \| Range: `31.29` – `266.89` |
| **Average / Median Rating** | **3.97 / 4.00** | Std Dev: `0.61` \| Scale: `1.0` – `5.0` |
| **Catalog Footprint** | **1,559 SKUs / 16 Types** | Across `3` high-level groups (`Food`, `Drinks`, `Non-Consumable`) |
| **Outlet Footprint** | **10 Outlets** | `4` Outlet Types, `3` Outlet Sizes, `3` Location Tiers (`2011–2022`) |
| **Top Product Categories** | **Fruits & Veg / Snacks** | `178,124.08` (`14.82%`) and `175,433.92` (`14.60%`) |
| **Top Outlet & Location** | **Supermarket Type1 / Tier 3** | `787,549.89` (`65.54%`) and `472,133.03` (`39.29%`) |

---

## 🎯 Business Context & Objectives

BlinkIT offers daily-use grocery and household products across multiple outlet formats and location tiers. Management needs a clear view of product, category, outlet, and location performance—backed by verified data quality—to guide inventory planning, merchandising, and sales improvement.

The notebook follows the **4 objectives** in the Sapphire IQ project brief:
1. **Understand the Business and Its Sales Performance:** Product catalog mix, outlet types/sizes/locations/years, overall sales volume, and customer ratings.
2. **Make Sure the Available Information Is Reliable:** Missing values (`Item Weight`), duplicates, outliers/anomalies (`Item Visibility == 0`, multi-size outlet IDs), and label standardization (`Item Fat Content`).
3. **Find Out What Is Driving Better Sales Performance:** Category, fat-content, outlet, and location comparisons plus correlations and top-vs.-bottom quartile comparisons.
4. **Help Management Make Better Business Decisions:** Top-contributing products and outlets, underperforming segments and data gaps, practical recommendations, and an interactive Jupyter dashboard.

---

## 🔍 Summary of Key Findings

* **Data Hygiene & Reliability Checks:** `Item Weight` has `1,463` missing rows (`17.17%`), resolved via SKU mean, `Item Type` mean, and median imputation. There are `0` exact duplicate rows, `526` zero-visibility entries (`Item Visibility == 0.0`), `5` raw `Item Fat Content` labels normalized into `Low Fat` (`64.60%` of sales) and `Regular` (`35.40%`), and `3` outlet IDs (`OUT010`, `OUT017`, `OUT045`) showing multiple `Outlet Size` labels in the raw data.
* **Category & Fat-Content Concentration:** `Fruits and Vegetables` (`14.82%`), `Snack Foods` (`14.60%`), and `Household` (`11.32%`) lead total sales, while `Seafood` (`0.76%`) and `Breakfast` (`1.30%`) are smallest.
* **Outlet & Location Drivers:** `Supermarket Type1` generates `65.54%` of total sales, `Medium` size outlets lead size segments (`42.27%`), and `Tier 3` leads location tiers (`39.29%`).
* **Weak Linear Correlations at Row Level:** Simple linear correlations with `Sales` are weak (`Item Weight`: $r \approx 0.027$, `Rating`: $r \approx 0.011$, `Item Visibility`: $r \approx -0.001$, `Outlet Age`: $r \approx 0.001$), showing that overall sales volume depends heavily on product/outlet mix rather than a single numeric attribute.

---

## 📚 Documentation Suite

* [`docs/BUSINESS_REQUIREMENTS.md`](docs/BUSINESS_REQUIREMENTS.md) — Objectives, tasks (`1.1–4.4`), and deliverables from the Sapphire IQ brief.
* [`docs/DATA_DICTIONARY.md`](docs/DATA_DICTIONARY.md) — Schema of all `12` raw fields and `6` engineered columns in the notebook.
* [`docs/EXECUTIVE_SUMMARY.md`](docs/EXECUTIVE_SUMMARY.md) — Concise management overview of performance, reliability checks, and interactive dashboard.
* [`docs/INSIGHTS_AND_RECOMMENDATIONS.md`](docs/INSIGHTS_AND_RECOMMENDATIONS.md) — Practical recommendations for catalog hygiene, core category execution, and store/niche optimization.

---

## 📁 Repository Structure

```text
blinkit-grocery-sales-analysis/
├── BlinkIT_Grocery_Sales_Analysis_v3.ipynb  # Full analysis + interactive ipywidgets dashboard
├── BlinkIT Grocery Data.xlsx                # Source dataset (8,523 rows x 12 columns)
├── docs/
│   ├── BUSINESS_REQUIREMENTS.md             # Sapphire IQ objectives & task mapping
│   ├── DATA_DICTIONARY.md                   # Source & engineered columns reference
│   ├── EXECUTIVE_SUMMARY.md                 # Management-ready summary
│   └── INSIGHTS_AND_RECOMMENDATIONS.md      # Actionable business recommendations
├── README.md                                # Repository overview
└── .gitignore                               # Jupyter checkpoints & Python cache ignore rules
```

---

## 🚀 How to Run

1. Place `BlinkIT_Grocery_Sales_Analysis_v3.ipynb` and `BlinkIT Grocery Data.xlsx` in the same directory.
2. Install dependencies if needed: `pip install pandas numpy matplotlib seaborn openpyxl ipywidgets jupyter`.
3. Open the notebook in Jupyter Notebook or JupyterLab and run **Kernel → Restart & Run All**.