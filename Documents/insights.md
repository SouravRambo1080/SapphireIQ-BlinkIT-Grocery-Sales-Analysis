# 💡 Insights & Recommendations — BlinkIT Grocery Sales Analysis

Based on the analysis of **8,523 records** in `BlinkIT Grocery Data.xlsx`, below are practical recommendations for management.

---

## 1. Protect Core High-Volume Categories & Store Formats
* **Finding:** **Fruits and Vegetables** (`14.82%`), **Snack Foods** (`14.60%`), and **Household** (`11.32%`) lead category sales, while **Low Fat** items generate **64.60%** of revenue and **Supermarket Type1** accounts for **65.54%**.
* **Recommendation:** Maintain strong inventory buffers, fast replenishment cycles, and high shelf/app prominence for daily-use staples in `Fruits and Vegetables`, `Snack Foods`, `Household`, and `Low Fat` lines—especially in `Supermarket Type1` and `Tier 3` / `Tier 2` stores.

## 2. Fix Catalog Visibility & Master Data Inconsistencies
* **Finding:** `526` rows have `Item Visibility == 0.0`, `4` SKUs lack `Item Weight` across the entire file, `Item Fat Content` had `5` unstandardized variants, and `OUT010`, `OUT017`, and `OUT045` appear with multiple `Outlet Size` labels.
* **Recommendation:** Audit zero-visibility items to confirm whether they are inactive or accidentally hidden from listings/shelves, complete missing SKU weight attributes, and enforce a single canonical `Outlet Size` per `Outlet Identifier` in master tables.

## 3. Target Niche Categories & Lower-Volume Outlets Strategically
* **Finding:** **Seafood** (`9,077.87` / `0.76%`) and **Breakfast** (`15,596.70` / `1.30%`) have the smallest sales shares, smaller outlets such as `OUT019` (`73,807.58`) and `OUT010` (`78,131.57`) trail top outlets (`OUT035` at `133,103.91`), and simple linear correlations between `Sales` and visibility, weight, or rating are weak ($|r| < 0.03$).
* **Recommendation:** Avoid assuming higher visibility alone will sharply lift per-row sales; instead, test tailored assortments, morning/breakfast or snack bundles, and store-specific stock targets in smaller outlets and niche categories while tracking margin and repeat demand.