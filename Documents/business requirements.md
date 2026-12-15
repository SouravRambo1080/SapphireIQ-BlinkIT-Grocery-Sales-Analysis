# 📋 Business Requirements Document (BRD)

**Project:** BlinkIT Grocery Sales Analysis  
**Domain:** Retail & Grocery Sales Analytics  
**Organization:** Sapphire IQ  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook  
**Dataset:** `BlinkIT Grocery Data.xlsx` (`BlinkIT Grocery Data` sheet — `8,523` rows, `12` columns)

---

## 1. Project Context & Purpose

BlinkIT sells grocery and daily-use products across multiple outlets and location tiers. Management needs a reliable, structured analysis of sales performance across products, categories, outlets, and locations—alongside data-quality checks and practical recommendations—presented clearly for both technical and non-technical stakeholders.

---

## 2. Objectives & Task Coverage

| Objective | Tasks Covered in Notebook | Key Focus |
| :--- | :--- | :--- |
| **Objective 1: Understand the Business and Its Sales Performance** | **Tasks 1.1 – 1.4** | Product types & groups (`Food`, `Drinks`, `Non-Consumable`), outlet types/sizes/locations/years, overall sales summary, and customer ratings. |
| **Objective 2: Make Sure the Available Information Is Reliable** | **Tasks 2.1 – 2.4** | Missing value detection & `Item Weight` imputation, duplicate & SKU consistency checks, IQR/visibility/outlet-size anomalies, and `Item Fat Content` standardization. |
| **Objective 3: Find Out What Is Driving Better Sales Performance** | **Tasks 3.1 – 3.4** | Sales & ratings by `Item Type` and cleaned fat content, outlet & location comparisons, correlation matrix, and top-vs.-bottom quartile comparisons. |
| **Objective 4: Help Management Make Better Business Decisions** | **Tasks 4.1 – 4.4** | Top-contributing categories, SKUs, outlets, and locations; underperforming areas & data caveats; practical recommendations + interactive `ipywidgets` dashboard. |