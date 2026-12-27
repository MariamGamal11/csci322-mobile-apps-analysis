# Documentation: Statistical Analysis & Modeling (Stage 4)

**Notebook:** `Analysis_and_Modeling.ipynb`  
**Dataset:** `apps_clean_all.csv` (`1,885` unique mobile apps, `0` missing values)  
**Purpose:** Formally tests and models our two research questions using Chi-Square hypothesis testing, Pearson correlation + scatter plots, Simple/Polynomial/Multiple Linear Regression (`sklearn`), a Training vs. Testing Learning Curve, and a Correlation Heatmap explaining why $R^2$ is ~9.4%.

---

## Direct Answers to Our Research Questions

- **Question 1 (*Are paid apps rated significantly higher than free apps?*):** **NO.**  
  Although paid apps average `+0.126★` higher overall ($p < 0.001$), that advantage is driven by Google Play's snowball-sampled paid games (`+0.222★`). On unbiased data—**Random-Only apps** (`+0.029★, p = 0.596`), **App Store** (`-0.097★, p = 0.162`), and the **Chi-Square high-rating test (`>= 4.5★`)** ($p = 0.056$ overall / $p = 0.160$ random-only)—paid apps are **not** significantly higher-rated. In addition, **Free apps are updated nearly twice as often within a month** (`31.8%` vs. `16.6%`, $\chi^2 = 66.75, p < 0.001$).
- **Question 2 (*Does how recently an app was updated relate to its rating?*):** **YES — statistically significant, but weak overall (strongest on App Store & Non-Games).**  
  Across all `1,885` apps, `days_log` and `rating` have a significant negative Pearson correlation (**`r = -0.096`, $p < 0.001$, $R^2 = 0.92\%$**). The relationship is driven by **App Store apps** (`r = -0.20, slope = -0.155★, R² = 3.88%, p < 0.001`) and **Non-Game apps** (`r = -0.15, slope = -0.137★, R² = 2.28%, p < 0.001`), while **Games** show no significant relationship (`p = 0.310`).

---

## Summary of Every Linear Regression Model in This Notebook

| # | Model (Section) | Inputs (`X`) → Target (`y`) | What It Represents | Key Result |
|---|---|---|---|---|
| **1** | **Q1 Rating-Gap Regressions** (Section 1.1) | `is_paid` → `rating` (Overall, Random-Only, Google Play, App Store) | Measures the exact `Paid − Free` rating gap and its $p$-value in each group. | Overall `+0.126★` ($p < 0.001$), **but** Random-Only `+0.029★` ($p = 0.596$) & App Store `-0.097★` ($p = 0.162$) are **not significant**. |
| **2** | **Simple Linear Regression — Q2** (Section 2.2, `sklearn`) | Z-scaled `days_log` → `rating` (80/20 Train/Test) | Straight line predicting rating from update recency alone. | Significant negative link (`r = -0.096, p < 0.001`), modest $R^2 \approx 0.9\%$. |
| **3** | **Polynomial Regression — Deg 2** (Section 2.2, `sklearn`) | `days_log` + `days_log²` → `rating` (80/20 Train/Test) | Tests whether a curved line fits better than a straight line. | Virtually identical $R^2$ to Degree 1 → straight line is better (avoids overfitting). |
| **4** | **Subgroup Simple Regressions** (Section 2.3) | `days_log` → `rating` for App Store, Google Play, Non-Games, Games | Checks which segments actually drive the update-recency trend. | Strongest on **App Store** (`-0.155★, R² = 3.88%`) and **Non-Games** (`-0.137★, R² = 2.28%`); **Games** stay flat (`p = 0.310`). |
| **5** | **Multiple Linear Regression — Model A** (Section 3, `sklearn`) | Z-scaled `days_log`, `price_log`, `rating_count_log` + `is_paid`, `is_app_store` + 14 One-Hot categories → `rating` (All Apps, 80/20) | Predicts rating from all valid app metadata together (no `sampling` column, zero data leakage). | **Train $R^2 = 9.32\%$**, **Test $R^2 = 9.40\%$**, **Test RMSE = `0.633★`**, **Test MAE = `0.450★`** — clean convergence, no overfitting. |
| **6** | **Multiple Linear Regression — Model B** (Section 3, `sklearn`) | Same 19 features on **Random-Only apps** (`n = 1,338`, 80/20) | Sensitivity check excluding snowball rows. | Overfits on the smaller split (`Train R² = 11.79%`, `Test R² = -5.35%`) due to 14 sparse category dummies, while core signs match (`days_log = -0.092`, `is_app_store = +0.376`). |

---

## Visual-by-Visual Documentation

### Section 1: Question 1 — Paid vs. Free Testing
1. **Visual 1A (`figures/01a_q1_overall_vs_random_diff.png`):** Overall vs. Random-Only & Store Paid − Free rating difference. Shows how the overall `+0.126★` gap disappears on Random-Only (`+0.029★, p = 0.596`) and App Store (`-0.097★, p = 0.162`).
2. **Visual 1B (`figures/01b_q1_chisquare_heatmaps.png`):** 2×2 Chi-Square heatmaps of `Free/Paid` × `High Rating (>= 4.5★)`. Confirms no statistically significant association overall ($p = 0.056$) or on Random-Only apps ($p = 0.160$).
3. **Visual 1C (`figures/01c_q1_q2_free_paid_update_recency.png`):** Grouped bar chart of `Free/Paid` × `update_group` ($\chi^2 = 66.75, p < 0.001$). Connects Q1 and Q2 by showing Free apps are updated nearly twice as often within a month (`31.8%` vs. `16.6%`).

### Section 2: Correlation Heatmap & Question 2 (Update Recency vs. Rating)
4. **Visual 2A (`figures/06_valid_numeric_correlation_heatmap.png`) — Placed Before Regression:** Correlation heatmap of the **4 pure continuous numeric features** (`Rating`, `Days Since Update (log)`, `Price EGP (log)`, `Rating Count (log)`). Reveals that every continuous feature has only a weak linear correlation with `Rating` (`|r| <= 0.15`: `Rating Count` `+0.15`, `Price` `+0.10`, `Days Since Update` `-0.10`), explaining in advance why Linear Regression $R^2$ stays around ~9–10% (~90% of rating depends on unobserved app quality).
5. **Visual 2B (`figures/02_q2_linear_vs_poly_regression.png`):** Direct **Pearson correlation (`r = -0.096, p < 0.001`) + Scatter Plot** of Train (`80%`) and Test (`20%`) apps with `sklearn` Linear (Deg 1) and Polynomial (Deg 2) regression lines. Proves the negative trend is statistically real, modest, and linear.
6. **Visual 2C (`figures/03_q2_subgroup_regression_lines.png`):** 2×2 subgroup scatter plots + fitted regression lines for **App Store**, **Google Play**, **Non-Games**, and **Games**, proving the effect is driven by App Store (`-0.155★, R² = 3.88%`) and Non-Games (`-0.137★, R² = 2.28%`).

### Section 3: Multiple Linear Regression (`sklearn`)
7. **Visual 4 (`figures/04_train_test_learning_curve.png`):** **Training vs. Testing Learning Curve** tracking Train and Test $R^2$ and RMSE across training sizes from `15%` to `100%`. Visually proves **Model A** converges cleanly (`Train R² = 9.32%` vs. `Test R² = 9.40%`, `Test RMSE = 0.633★`, `Test MAE = 0.450★`) with **no overfitting**, and confirms more rows wouldn't overcome the ~9.4% metadata ceiling.
