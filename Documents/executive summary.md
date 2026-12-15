# 📌 Executive Summary — BlinkIT Grocery Sales Analysis

**Prepared for:** Sapphire IQ Management & Project Review  
**Prepared by:** Ram (Data Analytics)  
**Notebook:** `BlinkIT_Grocery_Sales_Analysis_v3.ipynb`

---

## 1. Business Snapshot
Across **8,523 records** (`1,559` SKUs and `10` outlets), BlinkIT generated **1,201,681.49** in total sales (mean **140.99**, median **143.01**) with an average customer rating of **3.97 / 5.0** (median **4.00**).

## 2. Key Highlights Across Objectives
* **Product & Category Mix:** **Fruits and Vegetables** (`178,124.08` / `14.82%`) and **Snack Foods** (`175,433.92` / `14.60%`) are the top revenue categories, followed by **Household** (`135,976.53` / `11.32%`) and **Frozen Foods** (`118,558.88` / `9.87%`). Standardized **Low Fat** items account for **64.60%** of sales (`776,319.69`) versus **35.40%** for **Regular** (`425,361.80`).
* **Outlet & Location Structure:** **Supermarket Type1** drives **65.54%** of total sales (`787,549.89`), **Medium** outlets lead outlet-size totals (`507,895.74` / `42.27%`), and **Tier 3** leads location tiers (`472,133.03` / `39.29%`).
* **Data Reliability & Governance:** The dataset has `0` exact duplicate rows, but requires cleaning for `1,463` missing `Item Weight` values, `5` inconsistent `Item Fat Content` labels, `526` zero-visibility records, and `3` outlet IDs (`OUT010`, `OUT017`, `OUT045`) showing multiple `Outlet Size` labels.
* **Interactive Jupyter Dashboard:** Section 06 provides live `ipywidgets` dropdown filters (`Outlet Type`, `Location Tier`, `Fat Content`, and `Item Type`) driving a 5-metric KPI scorecard and a 2×2 chart grid.