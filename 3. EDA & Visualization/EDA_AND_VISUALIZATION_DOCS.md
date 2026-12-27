# Documentation: Exploratory Data Analysis & Visualization (Stage 3)

**Notebook:** `EDA_and_Visualization.ipynb`  
**Dataset:** `apps_clean_all.csv` (`1,885` unique mobile apps, `0` missing values)  
**Research Questions:**
- **Question 1 (Q1):** *Are paid apps rated significantly higher than free apps?*
- **Question 2 (Q2):** *Does how recently an app was updated relate to its rating?*

---

## Part 1: Univariate Exploration — Understanding Our Core Variables

### Visual 1: Rating Distribution (Histogram & Q-Q Plot)
- **File:** `figures/01_rating_distribution_qq.png`
- **What it means:** The histogram shows how app ratings (`1.0` to `5.0`) are distributed, with vertical lines for the **mean (`4.22`)** and **median (`4.41`)**. The Q-Q plot checks whether ratings follow a normal bell curve (dots on the straight line = normal; curved dots = skewed).
- **How it relates to Q1 & Q2:** `rating` is the target variable (Y) for **both** Q1 and Q2.
- **How it benefits us (Key Insight):** Proves that ratings are **heavily left-skewed** (most apps sit between `4.0` and `4.8` stars, with a long tail of low-rated apps down to `1.0`). Because the data is skewed, this tells us to report **both mean and median** and investigate the low-rating tail before jumping to conclusions.

---

### Visual 2: Skewness & Log Transformation Comparison
- **File:** `figures/02_log_transform_comparison.png`
- **What it means:** Compares raw `days_since_update` (`0` to `4,730` days) and raw `rating_count` (`15` to `7.23M`) on the left against their $\log_{10}(x + 1)$ versions (`days_log`, `rating_count_log`) on the right.
- **How it relates to Q1 & Q2:** Directly supports **Q2** (`days_log` is our main predictor for update recency) and prepares `rating_count_log` as a control variable for popularity.
- **How it benefits us (Key Insight):** Shows why raw values crush 90%+ of apps into one corner of a chart due to extreme outliers, whereas log-transformed values spread the data cleanly so scatter plots, correlations, and regression models work accurately.

---

### Visual 3: Dataset Composition (Update Recency, Price Tiers, and Categories)
- **File:** `figures/03_dataset_composition.png`
- **What it means:** Three bar charts showing the exact number of apps in each `update_group`, `price_group`, and `category_clean` (all with exact counts on each bar).
- **How it relates to Q1 & Q2:**
  - Confirms **Q2** has balanced sample sizes across all 4 update recency groups (`345` to `556` apps each).
  - Flags a major confounder for **Q1**: `Games` alone makes up **46% of the dataset (`872` apps)**.
- **How it benefits us (Key Insight):** Gives immediate context on what is inside the dataset and warns us early that we **must** separate `Games` from `Non-Games` when comparing Paid vs. Free apps.

---

## Part 1B: Rating Outliers Investigation — Why Do So Many Outliers Exist?

### Visual 4A: Identifying the 92 Rating Outliers (IQR Fence = 2.88 Stars)
- **File:** `figures/04a_rating_outliers_detection.png`
- **What it means:** Applies the IQR rule ($Q_1 - 1.5 \times IQR = 2.88$ stars) to highlight the **92 low-rating outlier apps (`4.9%` of the dataset)** in coral on both a histogram and a boxplot.
- **How it relates to Q1 & Q2:** Before comparing group averages in Q1 and Q2, we need to verify whether those 92 low-rated apps are data errors (to remove) or real apps (to keep).
- **How it benefits us (Key Insight):** Paired with real app examples (*Voice Remover* at `1.00` star, last updated `4,043` days ago; *avplayer* at `1.00` star, `3,471` days ago), this proves the outliers are **real broken/abandoned apps—not data errors**, so we keep them in our analysis.

---

### Visual 4B: Why Do These Outliers Exist? (Outliers vs. Normal Apps)
- **File:** `figures/04b_why_outliers_exist.png`
- **What it means:** A 3-panel bar chart comparing outlier rates (`%` below `2.88` stars) across Free vs. Paid and Non-Games vs. Games, across `update_group`, and comparing median `rating_count` between normal apps and outliers.
- **How it relates to Q1 & Q2:**
  - Connects to **Q1:** **76%** of outliers are Free apps (`6.2%` outlier rate vs. `2.9%` for Paid), and **81.5%** are Non-Games (`7.4%` vs. `1.9%` for Games).
  - Connects to **Q2:** **67%** of outliers haven't been updated in `3–12 months` or `Over a year` (median `194` days vs. `117` days for normal apps).
- **How it benefits us (Key Insight):** Explains *why* the low-rating tail exists: small, niche, free Non-Game apps (median `136.5` ratings vs. `688` for normal apps) that stop receiving updates are much more likely to drop below `2.88` stars.

---

### Visual 4C: Outlier Rate (%) by Exact Category (`category_clean`)
- **File:** `figures/04c_outlier_rate_by_category.png`
- **What it means:** Horizontal bar chart ranking all 15 categories by their **percentage** of apps below `2.88` stars, labeled with both `%` and `(outliers/total)`.
- **How it relates to Q1 & Q2:** Prevents a misleading conclusion about categories: `Games` has `17` outliers only because it has `872` total apps—its actual outlier rate is tiny (**1.9%**, 2nd lowest).
- **How it benefits us (Key Insight):** Reveals that **real-world service & streaming categories** drive the outliers: **Travel & Navigation (`16.7%`)**, **Entertainment & Sports (`16.0%`)**, and **Shopping & Food (`10.0%`)** have **5× to 9× higher outlier rates** than Games, while **Music has `0.0%` outliers (`0/59`)**.

---

## Part 2: Question 2 — Does How Recently an App Was Updated Relate to Its Rating?

### Visual 5: Rating by Update Recency (`update_group` × `rating`)
- **File:** `figures/05_q2_rating_by_update_group.png`
- **What it means:** Left panel shows ordered boxplots (`Within a month` → `Over a year`) with a dashed mean line; right panel shows a clean bar chart of the exact group means (`4.30` → `4.24` → `4.21` → `4.15`).
- **How it relates to Q2:** This is the **main visual answer to Q2**.
- **How it benefits us (Key Insight):** Shows two patterns at once: (1) ratings drop **monotonically** step-by-step the longer an app goes unupdated (`-0.15★` total), and (2) rating spread widens (`std` grows from `0.61` to `0.74`), meaning older apps accumulate more 1–2 star complaints.

---

### Visual 6: Continuous Relationship — Update Recency (`days_log`) vs. Rating
- **File:** `figures/06_q2_days_log_vs_rating_scatter.png`
- **What it means:** Scatter plot of every individual app's `days_log` (with readable day tick labels: `0d`, `1mo`, `1yr`, `10yr`) vs. `rating`, with a fitted straight line and Pearson correlation (`r = -0.096`).
- **How it relates to Q2:** Shows the continuous day-by-day relationship behind Q2 instead of only 4 grouped buckets.
- **How it benefits us (Key Insight):** Gives an honest reality check: while the direction is negative, the dots are widely scattered—update recency helps, but it is **not** the sole driver of an app's rating. (Sets up Linear Regression in Stage 4.)

---

### Visual 7: Update Recency vs. Rating Split by Free vs. Paid
- **File:** `figures/07_q2_update_group_by_paid_free.png`
- **What it means:** Grouped boxplot showing `update_group` vs. `rating` side-by-side for **Free** (blue) and **Paid** (coral) apps.
- **How it relates to Q1 & Q2:** Bridges both questions by checking whether stale apps lose ratings in **both** Free and Paid apps.
- **How it benefits us (Key Insight):** Shows that older, unupdated apps develop wider low-rating tails—especially among Free apps—confirming that pricing and maintenance interact.

---

### Visual 7B: Update Recency Split by Store and by Games vs. Non-Games
- **File:** `figures/07b_q2_update_recency_by_store_and_games.png`
- **What it means:** Two side-by-side grouped bar charts of mean rating across `update_group`—Left split by **Google Play vs. App Store**, Right split by **Games vs. Non-Games**.
- **How it relates to Q2:** Tests whether the update recency trend is universal or driven by specific types of apps.
- **How it benefits us (Key Insight):** Uncovers two major subgroup insights:
  1. The drop is **almost 5× steeper on the App Store** (`4.51` → `4.17`, `-0.34★`) than on Google Play (`4.21` → `4.14`, `-0.07★`).
  2. **Non-Games** drop sharply when unupdated (`4.28` → `4.02`, `-0.26★`), whereas **Games** barely move (`4.33` → `4.27`, `-0.06★`) because finished games remain playable without constant updates while utilities/services break over time.

---

## Part 3: Question 1 — Are Paid Apps Rated Significantly Higher Than Free Apps?

### Visual 8: Overall Paid vs. Free Rating Comparison
- **File:** `figures/08_q1_paid_vs_free_overall.png`
- **What it means:** Left shows a boxplot of all `1,137` Free apps vs. all `748` Paid apps; right shows a bar chart of their overall means (`4.17` vs. `4.30`).
- **How it relates to Q1:** Presents the **initial overall comparison** for Q1 before controlling for confounders.
- **How it benefits us (Key Insight):** Shows why Paid apps *initially look* higher-rated (`+0.13★`) and more consistent (`std 0.58` vs. `0.72`)—setting up the deeper confounder checks in Visuals 9 and 10.

---

### Visual 9: Games vs. Non-Games — Free vs. Paid Across Google Play & App Store
- **File:** `figures/09_q1_games_nongames_by_store_bar.png`
- **What it means:** Two grouped bar charts with exact means and sample sizes `(n=...)` on every bar—Left for **Games**, Right for **Non-Games**, comparing Free vs. Paid inside **Google Play** and **App Store**.
- **How it relates to Q1:** Directly controls for both **Store** and **Games vs. Non-Games** at the same time.
- **How it benefits us (Key Insight):** Reveals the **Store Reversal**:
  - On **Google Play**, Paid beats Free in both Games (`4.32` vs. `4.19`) and Non-Games (`4.31` vs. `4.06`).
  - On the **App Store**, Games are tied (`4.40` vs. `4.39`) and **Free Non-Games actually beat Paid Non-Games (`4.29` vs. `4.12`)**!

---

### Visual 10: Sampling & Category Bias Check — Random-Only vs. All Data
- **File:** `figures/10_q1_bias_check_random_only.png`
- **What it means:** Left compares mean ratings of `Random Free` (`4.17`), `Random Paid` (`4.20`), and `Snowball Paid` (`4.33`); right compares Free vs. Paid by store using **Random-Only apps** (`n = 1,338`, zero snowball bias).
- **How it relates to Q1:** Directly tests whether our snowball sampling of Google Play paid games created the apparent Paid > Free advantage.
- **How it benefits us (Key Insight):** Proves that on **Random-Only apps**, Free (`4.17`) and Paid (`4.20`) are nearly identical (`+0.03★`). The overall Paid boost came primarily from `Snowball Paid` apps (`4.33`), which are mostly well-known games recommended by Google Play.

---

### Visual 11: Rating by Price Tier (`price_group` × `rating`)
- **File:** `figures/11_q1_rating_by_price_group.png`
- **What it means:** Boxplot + bar chart across all 5 ordered price tiers (`Free` → `Low` → `Medium` → `High` → `Very high`).
- **How it relates to Q1:** Adds nuance beyond binary Free/Paid by checking whether *higher prices* keep producing higher ratings.
- **How it benefits us (Key Insight):** Discovers a **price sweet spot**: ratings rise up to the `High` tier (`4.42`, tightest spread `std = 0.34`), then **drop back down** at `Very high` (`4.24`, `std = 0.67`), where expensive apps face harsher user expectations.

---

## Part 4: Multivariate Overview & Category Context

### Visual 12: Correlation Heatmap of Numeric & Log Features
- **File:** `figures/12_correlation_heatmap.png`
- **What it means:** Color-coded grid of Pearson correlation ($r$) between every pair of numeric and log-transformed variables.
- **How it relates to Q1 & Q2:** Puts `days_log` (Q2) and `price_log` (Q1) side-by-side with `rating_count_log` (popularity).
- **How it benefits us (Key Insight):** Reveals that **popularity (`rating_count_log`, $r = +0.15$)** correlates more strongly with rating than either update recency (`-0.10`) or price (`+0.10`), justifying its inclusion as a control variable in Stage 4's Multiple Regression.

---

### Visual 13: Mean App Rating by Category (`category_clean`)
- **File:** `figures/13_rating_by_category.png`
- **What it means:** Horizontal bar chart ranking all 15 categories by mean rating (zoomed to `3.5–4.6` with a dashed line at the overall `4.22` mean).
- **How it relates to Q1 & Q2:** Connects directly back to Visual 4C (Outlier Rate by Category).
- **How it benefits us (Key Insight):** Confirms that the highest-rated category (**Music: `4.39`**) had `0%` outliers, while the lowest-rated categories (**Entertainment & Sports: `3.88`**, **Travel & Navigation: `3.97`**) had the highest outlier rates (`16%–17%`).

---

## Recommended Hero Visuals for Your Presentation
If you want the strongest, tightest visual story for your slides, use:
- **Context & Outliers:** Visual 1 + Visual 4C
- **Question 2:** Visual 5 + Visual 7B
- **Question 1:** Visual 8 + Visual 9 + Visual 10
- **Big Picture:** Visual 12
