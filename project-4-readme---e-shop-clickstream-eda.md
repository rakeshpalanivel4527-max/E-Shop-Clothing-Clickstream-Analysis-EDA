# 🛍️ E-Shop Clothing Clickstream & User Behavior (2008) – EDA

Exploratory Data Analysis of the **E-Shop Clothing 2008 Clickstream** dataset to uncover shopping patterns, category attention, page-slot visibility, pricing behavior, and photography effectiveness, built with **Python**.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-Analytics-150458?logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-Plots-11557C) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## 📌 Project Overview

* **Dataset:** Clickstream Data for Online Shopping (`e-shop clothing 2008.csv`, semicolon-separated)
* **Size:** **165,474 click records × 14 columns** across **24,026 unique sessions** (Apr–Aug 2008)
* **Data Quality:** `0.0%` missing values, `0.0%` exact duplicate rows.
* **Key Metrics:** Average item price **`$43.80`** (range `$18–$82`), average click `order` **`9.82`** (max `195`).

---

## 🔄 Analytical Pipeline

```mermaid
flowchart LR
    A[1. Load & Inspect<br/>165,474 clicks x 14 cols] --> B[2. Data Quality Check<br/>0% nulls, 0% duplicates]
    B --> C[3. Category & UX EDA<br/>Sessions, clicks, location]
    C --> D[4. Price & Geo Analysis<br/>price 2 tiers, Top 10 countries]
    D --> E[5. Session & Photo EDA<br/>order_max, model photography]
    E --> F[6. Merchandising Plan<br/>UX & localization fixes]
```

---

## 📊 Key Findings & Visualizations

### 1. Total Clicks by Main Category

**`1-trousers`** dominates both unique sessions (`13,082`) and total click volume (`49,742`).

```mermaid
xychart-beta
    title "Total Clicks by Main Product Category"
    x-axis ["1-trousers", "2-skirts", "3-blouses", "4-sale"]
    y-axis "Total Clicks" 0 --> 55000
    bar [49742, 38408, 38577, 38747]
```

### 2. Unique Sessions by Top Countries

Traffic is overwhelmingly concentrated in **Country `29`** (`19,582` sessions, **>81%** of all store sessions).

```mermaid
xychart-beta
    title "Top 5 Countries by Unique Sessions"
    x-axis ["Country 29", "Country 9", "Country 46", "Country 24", "Country 44"]
    y-axis "Unique Sessions" 0 --> 21000
    bar [19582, 2261, 681, 527, 240]
```

---

## 📈 Key Results Summary

| Measure | Value |
| --- | --- |
| Total Clicks / Unique Sessions | **165,474** / **24,026** |
| Top Category (Sessions / Clicks) | **1-trousers** (13,082 / 49,742) |
| Highest Mean Price Category | **2-skirts** (\$51.19) |
| Lowest Mean Price Category | **4-sale** (\$36.23) |
| Price Tier Split (`price 2`) | **84,695** (above avg) vs. **80,779** (not above avg) |
| Dominant Country | **Country 29** (19,582 sessions, >81%) |
| Top Page Locations (Sessions) | **Location 2** (14,168), **Location 1** (13,804) |
| Best Model Photography | **1 - En face** (outperforms Profile) |
| Extreme Click Outlier | **195 clicks** (median: 6) |

## 💡 Recommendations

1. **Optimize Top-of-Page Placement:** Reserve high-visibility slots (**Locations `1` and `2`**) for high-margin SKUs (like **`2-skirts`**) and seasonal promotions.
2. **Standardize En-Face Photography:** Prioritize **`1 - En face`** imagery for hero listings and A/B test updating **`2 - Profile`** listings to lift engagement.
3. **Diversify Geographic Reach:** Maintain localization for **Country `29`** while launching targeted acquisition campaigns in secondary markets (**Countries `9`, `46`, and `24`**).
4. **Monitor Extreme Click Sessions:** Investigate and filter ultra-long sessions (`order > 50–195`) for potential bot traffic before building predictive conversion models.

## 🛠️ How to Run

1. Place `e-shop clothing 2008.csv` in this folder.

2. Install libraries:

   ```bash
   pip install pandas matplotlib jupyter
   ```

3. Open and run all cells in `Project-04.ipynb`.

## 📂 Repository Files

* `Project-04.ipynb` — Full Python EDA notebook
* `e-shop clothing 2008.csv` — Source dataset

---

## Author

**Mohamed Riyaz** | [GitHub](https://github.com/MOHAMEDRIYAZ31) | [Email](mailto:riyaz312005@gmail.com)