# Documentation: Exploratory Data Analysis & Visualization (Stage 3)

**Notebook:** `EDA_and_Visualization.ipynb`  
**Dataset:** `apps_clean_all.csv` (`1,885` unique mobile apps, `0` missing values)  
**Research Questions:**
- **Question 1 (Q1):** *Are paid apps rated significantly higher than free apps?*
- **Question 2 (Q2):** *Does how recently an app was updated relate to its rating?*

---

## Part 1: Univariate Exploration & Rating Outliers

### Visual 1: Rating Distribution & IQR Outliers (Fence = 2.88 Stars)
- **File:** `figures/01_rating_distribution_outliers.png`
- **What it means:** Left shows the rating histogram with **Mean (`4.22`)**, **Median (`4.41`)**, and the **92 low-rating IQR outliers (`< 2.88★`)** highlighted in coral; right shows the horizontal rating boxplot.
- **How it relates to Q1 & Q2:** `rating` is the target variable (Y) for both Q1 and Q2.
- **How it benefits us (Key Insight):** Shows ratings are **heavily left-skewed** (most apps sit between `4.0` and `4.8` stars) with `92` low-rating outliers (`4.9%`). Paired with real app examples (*Voice Remover* at `1.00★`, last updated `4,043` days ago; *avplayer* at `1.00★`, `3,471` days ago), it proves these are real broken/abandoned apps—not data errors—so we keep them and report both mean and median.

---

### Visual 2: Skewness & Log Transformation Comparison
- **File:** `figures/02_log_transform_comparison.png`
- **What it means:** Compares raw `days_since_update` (`0` to `4,730` days) and raw `rating_count` (`15` to `7.23M`) on the left against their $\log_{10}(x + 1)$ versions (`days_log`, `rating_count_log`) on the right.
- **How it relates to Q1 & Q2:** Directly supports **Q2** (`days_log`) and prepares `rating_count_log` for Stage 4 correlation and regression.
- **How it benefits us (Key Insight):** Shows why extreme right-skewed outliers squish raw distributions into one corner, and how log transformation spreads them cleanly for analysis.

---

### Visual 3: Dataset Composition (Update Recency, Price Tiers, and Categories)
- **File:** `figures/03_dataset_composition.png`
- **What it means:** Three bar charts showing exact app counts in each ordered `update_group`, `price_group`, and `category_clean`.
- **How it relates to Q1 & Q2:** Confirms balanced sample sizes across all 4 update groups (`345–556` apps each) for Q2, and warns us that `Games` alone is **46% of the dataset (`872` apps)**—a major confounder for Q1.
- **How it benefits us (Key Insight):** Gives immediate context on dataset composition and justifies separating Games from Non-Games in Part 3.

---

### Visual 4A: Why Do These Outliers Exist? (Outliers vs. Normal Apps)
- **File:** `figures/04b_why_outliers_exist.png`
- **What it means:** 3-panel bar chart comparing outlier rates (`%` below `2.88★`) by Free/Paid and Non-Games/Games, by `update_group`, and comparing median `rating_count` between normal apps and outliers.
- **How it relates to Q1 & Q2:** Shows **76%** of outliers are Free (`6.2%` rate vs. `2.9%` Paid), **81.5%** are Non-Games (`7.4%` vs. `1.9%` Games), and **67%** haven't been updated in 3+ months.
- **How it benefits us (Key Insight):** Explains that small, niche, free Non-Game apps (median `136.5` ratings vs. `688` for normal apps) are far more likely to drop below `2.88` stars.

---

### Visual 4B: Outlier Rate (%) by Exact Category (`category_clean`)
- **File:** `figures/04c_outlier_rate_by_category.png`
- **What it means:** Horizontal bar chart ranking all 15 categories by their **percentage** of apps below `2.88★`, labeled with both `%` and `(outliers/total)`.
- **How it relates to Q1 & Q2:** Prevents a raw-count trap: `Games` has 17 outliers only because there are 872 games—its actual outlier rate is tiny (**1.9%**, 2nd lowest).
- **How it benefits us (Key Insight):** Reveals that real-world service & streaming categories drive the outliers: **Travel & Navigation (`16.7%`)**, **Entertainment & Sports (`16.0%`)**, and **Shopping & Food (`10.0%`)**, while **Music has `0.0%` outliers (`0/59`)**.

---

## Part 2: Question 2 — Does How Recently an App Was Updated Relate to Its Rating?

### Visual 5: Rating by Update Recency (`update_group` × `rating`)
- **File:** `figures/05_q2_rating_by_update_group.png`
- **What it means:** Ordered boxplot with a dashed mean line (left) paired with a clean mean bar chart (right: `4.30` → `4.24` → `4.21` → `4.15`).
- **How it relates to Q2:** Main visual answer to Q2.
- **How it benefits us (Key Insight):** Shows ratings drop **monotonically** every step as apps go longer without updates (`-0.15★`), while spread widens (`std 0.61` → `0.74`).

---

### Visual 6: Update Recency Split by Store and by Games vs. Non-Games
- **File:** `figures/07b_q2_update_recency_by_store_and_games.png`
- **What it means:** Two side-by-side grouped bar charts of mean rating across `update_group`—Left split by **Google Play vs. App Store**, Right split by **Games vs. Non-Games**.
- **How it relates to Q2:** Tests which app segments actually drive the update-recency pattern.
- **How it benefits us (Key Insight):** Reveals the drop is **nearly 5× steeper on the App Store** (`4.51` → `4.17`, `-0.34★`) than Google Play (`-0.07★`), and strong in **Non-Games** (`4.28` → `4.02`, `-0.26★`) while **Games** barely move (`4.33` → `4.27`).

---

## Part 3: Question 1 — Are Paid Apps Rated Significantly Higher Than Free Apps?

### Visual 7: Overall Paid vs. Free Rating Comparison
- **File:** `figures/08_q1_paid_vs_free_overall.png`
- **What it means:** Boxplot (left) and mean bar chart (right) comparing all `1,137` Free apps (`4.17★`) vs. all `748` Paid apps (`4.30★`).
- **How it relates to Q1:** Initial headline comparison for Q1 before controlling for confounders.
- **How it benefits us (Key Insight):** Shows why Paid apps initially look higher (`+0.13★`) and more consistent (`std 0.58` vs. `0.72`), setting up the confounder checks in Visuals 8–10.

---

### Visual 8: Games vs. Non-Games Overall Rating Comparison
- **File:** `figures/08_q1_games_vs_nongames_overall.png`
- **What it means:** Boxplot (left) and mean bar chart (right) comparing **Non-Games (`4.15★`)** vs. **Games (`4.30★`)** overall (matching Visual 7's exact layout).
- **How it relates to Q1:** Demonstrates why category mix is a major confounder—Games average `+0.15★` higher than Non-Games, and paid apps are heavily concentrated in Games.
- **How it benefits us (Key Insight):** Visually justifies separating Games from Non-Games before judging Free vs. Paid.

---

### Visual 9: Games vs. Non-Games — Free vs. Paid Across Google Play & App Store
- **File:** `figures/09_q1_games_nongames_by_store_bar.png`
- **What it means:** Two grouped bar charts (Left = **Games**, Right = **Non-Games**) comparing Free vs. Paid across **Google Play** and **App Store** with exact means and `(n=...)` on every bar.
- **How it relates to Q1:** Controls for both **Store** and **Games vs. Non-Games** simultaneously.
- **How it benefits us (Key Insight):** Exposes the **Store Reversal**—Paid beats Free on Google Play (`4.32 vs. 4.19` in Games; `4.31 vs. 4.06` in Non-Games), whereas on the **App Store**, Games are tied (`4.40 vs. 4.39`) and **Free Non-Games beat Paid Non-Games (`4.29 vs. 4.12`)**!

---

### Visual 10: Sampling & Category Bias Check — Random-Only vs. All Data
- **File:** `figures/10_q1_bias_check_random_only.png`
- **What it means:** Left compares `Random Free` (`4.17`), `Random Paid` (`4.20`), and `Snowball Paid` (`4.33`); right compares Free vs. Paid by store using **Random-Only apps** (`n = 1,338`, zero snowball bias).
- **How it relates to Q1:** Directly checks whether snowball-sampled Google Play paid games inflated the overall Paid average.
- **How it benefits us (Key Insight):** Proves that on **Random-Only apps**, Paid (`4.20`) and Free (`4.17`) are nearly identical (`+0.03★`).

---

### Visual 11: Mean Rating by Price Tier (`price_group` × `rating`)
- **File:** `figures/11_q1_rating_by_price_group.png`
- **What it means:** Clean ordered bar chart of mean rating across all 5 price tiers (`Free` → `Low` → `Medium` → `High` → `Very high`).
- **How it relates to Q1:** Goes beyond binary Free/Paid to check whether higher prices keep raising ratings.
- **How it benefits us (Key Insight):** Reveals a **price sweet spot** at `High` (`4.42★`), followed by a drop at `Very high` (`4.24★`) where expensive apps face stricter user expectations.

---

## Part 4: Category Context

### Visual 12: Mean App Rating by Category (`category_clean`)
- **File:** `figures/13_rating_by_category.png`
- **What it means:** Horizontal bar chart ranking all 15 categories by mean rating (zoomed to `3.5–4.6` with a dashed overall mean line at `4.22★`).
- **How it relates to Q1 & Q2:** Ties directly back to Visual 4B (Outlier Rate by Category).
- **How it benefits us (Key Insight):** Confirms **Music (`4.39★`, `0%` outliers)** leads all categories, while **Entertainment & Sports (`3.88★`, `16.0%` outliers)** and **Travel & Navigation (`3.97★`, `16.7%` outliers)** sit at the bottom.
