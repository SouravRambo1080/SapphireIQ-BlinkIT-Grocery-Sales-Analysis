# 📖 Data Dictionary & Engineered Columns

This document describes the **12 raw columns** from `BlinkIT Grocery Data.xlsx` (`BlinkIT Grocery Data` sheet) and the **6 engineered columns** created in `BlinkIT_Grocery_Sales_Analysis_v3.ipynb`.

---

## 1. Raw Source Columns (`12 Columns`)

| Column Name | Type | Description & Data Notes |
| :--- | :--- | :--- |
| `Item Fat Content` | String | Fat label (`5` raw values: `Low Fat`, `LF`, `low fat`, `Regular`, `reg`; `8,523` non-null). |
| `Item Identifier` | String | Unique product/SKU code (`1,559` unique SKUs; prefixed by `FD`, `DR`, or `NC`). |
| `Item Type` | String | Product category (`16` categories, e.g., `Fruits and Vegetables`, `Snack Foods`, `Household`). |
| `Outlet Establishment Year` | Integer | Year the outlet was established (`2011` to `2022`). |
| `Outlet Identifier` | String | Unique outlet code (`10` outlets: `OUT010`–`OUT049`). |
| `Outlet Location Type` | String | City/location tier (`Tier 1`, `Tier 2`, `Tier 3`). |
| `Outlet Size` | String | Store size classification (`Small`, `Medium`, `High`). |
| `Outlet Type` | String | Store format (`4` types, led by `Supermarket Type1`). |
| `Item Visibility` | Float | Product visibility measure (`526` rows have value `0.0`). |
| `Item Weight` | Float | Product weight (`1,463` missing values / `17.17%` in raw data). |
| `Sales` | Float | Sales figure per record (`1,201,681.49` total; mean `140.99`, range `31.29`–`266.89`). |
| `Rating` | Float | Customer rating (`1.0` to `5.0`; mean `3.97`, median `4.00`). |

---

## 2. Engineered Columns Created in Jupyter (`6 Columns`)

| Engineered Column | Logic / Derivation | Purpose |
| :--- | :--- | :--- |
| `Item_Group` | Mapped from `Item Identifier` prefix (`NC` → `Non-Consumable`, `DR` → `Drinks`, else `Food`) | High-level catalog grouping (Task 1.1). |
| `Item_Weight_Clean` | Imputed via SKU mean → `Item Type` mean → overall median | Eliminates missing weights for numeric analysis (Task 2.1). |
| `Zero_Visibility_Flag` | `Item Visibility == 0` | Flags zero-visibility records (`526` rows) during audit (Task 2.3). |
| `Item_Fat_Content_Clean` | Standardized `LF` & `low fat` → `Low Fat`; `reg` → `Regular` | Ensures consistent fat-content comparison (Task 2.4). |
| `Outlet_Age` | `max(Outlet Establishment Year) - Outlet Establishment Year` | Measures relative outlet tenure in years (Task 2.4 & 3.3). |