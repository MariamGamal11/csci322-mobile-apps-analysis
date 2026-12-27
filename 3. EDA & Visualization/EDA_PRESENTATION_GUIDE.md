# Presentation Guide: Stage 3 — Exploratory Data Analysis & Visualization

**Dataset:** `apps_clean_all.csv` (`1,885` unique apps, `0` missing values, all $\ge 15$ ratings)  
**Notebook:** `EDA_and_Visualization.ipynb`  
**Research Questions:**
- **Question 1 (Q1):** *Are paid apps rated significantly higher than free apps?*
- **Question 2 (Q2):** *Does how recently an app was updated relate to its rating?*

---

## Slide 1: EDA Overview & Rating Distribution (Visual 1)
- **Visual to insert:** `figures/01_rating_distribution_outliers.png`
- **On-Slide Bullet Points:**
  - Clean dataset: **1,885** unique apps (`0` missing values, all $\ge 15$ ratings).
  - Ratings are **left-skewed**: Mean = **`4.22★`**, Median = **`4.41★`**.
  - **92 IQR outliers (`4.9%`)** fall below the **`2.88★`** lower fence.
- **What to Say:**
  > "Before answering our two research questions, we explored our clean dataset of 1,885 apps. First, looking at our target variable `rating`, it is strongly left-skewed—most apps sit between 4.0 and 4.8 stars, with a median of 4.41 and a mean of 4.22. Because of this skew, we report both mean and median throughout our analysis. We also spotted 92 low-rating apps below the 2.88-star IQR fence, so we investigated whether those outliers are data errors or real apps."

---

## Slide 2: Skewness & Why We Used Log10 Scaling (Visual 2)
- **Visual to insert:** `figures/02_log_transform_comparison.png`
- **On-Slide Bullet Points:**
  - Raw `days_since_update` (`0–4,730` days) & `rating_count` (`15–7.2M`) are severely right-skewed.
  - Just **10 mega-apps** squash `1,875` apps (`99.5%`) into one bar on raw `rating_count`.
  - **Log10 scale** reveals the true distribution cleanly (`+1` = 10× larger).
- **What to Say:**
  > "Our numeric predictors had extreme right-skewness. On raw `rating_count` on the bottom left, just 10 giant apps with millions of ratings—like Avast Antivirus with 7.2 million—squash 99.5% of our dataset into one unreadable bar. Applying a base-10 log transform on the right spreads the data out cleanly, where every +1 step means 10 times bigger, making the distributions readable and ready for correlation and regression."

---

## Slide 3: Dataset Composition & Early Warning Sign (Visual 3)
- **Visual to insert:** `figures/03_dataset_composition.png`
- **On-Slide Bullet Points:**
  - **Update Recency:** Balanced across all 4 groups (`345–556` apps each) → reliable base for **Q2**.
  - **Categories:** **`Games` = 872 apps (46% of dataset)** — key confounder for **Q1**.
  - Paid apps were intentionally oversampled (~40% here vs. ~3–5% in real stores).
- **What to Say:**
  > "Here is what makes up our 1,885 apps. The four update-recency groups are well balanced with 345 to 556 apps each, which gives us reliable comparisons for Question 2. However, notice at the bottom that Games alone make up 46% of the dataset—872 apps. That gave us an early warning that we must separate Games from Non-Games when analyzing Question 1."

---

## Slide 4: Why Do Those 92 Rating Outliers Exist? (Visual 4A)
- **Visual to insert:** `figures/04b_why_outliers_exist.png`
- **On-Slide Bullet Points:**
  - **76%** of outliers are **Free** (`6.2%` outlier rate vs. `2.9%` Paid).
  - **81.5%** are **Non-Games** (`7.4%` rate vs. `1.9%` Games).
  - **5× fewer ratings:** Outliers have median **`136` ratings** vs. **`688`** for normal apps.
  - **Decision:** Kept all 92 outliers (real broken/abandoned apps, e.g., *Voice Remover* `1.0★`, 4,043 days old—not data errors).
- **What to Say:**
  > "Instead of blindly deleting the 92 rating outliers, we investigated why they exist. They are mostly Free apps, Non-Games, and smaller niche apps with 5 times fewer ratings than normal apps. Checking real examples like 'Voice Remover'—1 star, last updated over 4,000 days ago—proved these are genuinely broken or abandoned apps rather than data mistakes, so we kept them."

---

## Slide 5: Which Categories Drive the Outliers? (Visual 4B)
- **Visual to insert:** `figures/04c_outlier_rate_by_category.png`
- **On-Slide Bullet Points:**
  - Dashed benchmark line = **`4.9%`** overall average outlier rate (`92 / 1,885`).
  - **Highest outlier rates:** Travel & Navigation (**`16.7%`**), Entertainment & Sports (**`16.0%`**), Shopping & Food (**`10.0%`**).
  - **Lowest outlier rates:** Games (**`1.9%`**), Music (**`0.0%`** — zero outliers!).
- **What to Say:**
  > "Checking outlier rates by exact category prevented a raw-count trap: Games has 17 outliers only because there are 872 games—its actual outlier rate is just 1.9%, the second lowest! The bars above the 4.9% average line show the real culprits: real-world service and streaming categories like Travel & Navigation at 16.7% and Entertainment & Sports at 16%, over 3 times the average. Meanwhile, Music has zero outliers."

---

## Slide 6: Question 2 — Rating by Update Recency (Visual 5)
- **Visual to insert:** `figures/05_q2_rating_by_update_group.png`
- **On-Slide Bullet Points:**
  - **Q2:** *Does how recently an app was updated relate to its rating?*
  - **Consistent but modest downward trend:** `4.30★` → `4.24★` → `4.21★` → `4.15★` (`-0.15★` drop).
  - **Wide spread inside every group:** `std` grows from `0.61` to `0.74` (heavy overlap on the boxplot).
- **What to Say:**
  > "Moving to Question 2: when we order apps chronologically from updated within a month to over a year ago, average ratings show a consistent but modest downward trend—dropping 0.15 stars from 4.30 down to 4.15—while the spread widens from 0.61 to 0.74 as older apps collect more 1- and 2-star complaints. Notice on the left boxplot that the spread within each group is 4 to 5 times wider than the 0.15-star drop between groups—which explains why the group trend is real, yet the individual-level correlation in Stage 4 is weak."

---

## Slide 7: Question 2 Deep Dive — Store & Games vs. Non-Games (Visual 6)
- **Visual to insert:** `figures/07b_q2_update_recency_by_store_and_games.png`
- **On-Slide Bullet Points:**
  - **By Store:** Drop is **nearly 5× steeper on App Store** (`4.51` → `4.17`, `-0.34★`) than Google Play (`-0.07★`).
  - **By Category Group:** **Non-Games** drop sharply (`4.28` → `4.02`, `-0.26★`); **Games** stay nearly flat (`4.33` → `4.27`, `-0.06★`).
- **What to Say:**
  > "We then checked whether this update-recency pattern holds across stores and app types—and found two clear subgroup stories. On the left, the drop is almost 5 times steeper on the App Store than on Google Play. On the right, Non-Game apps like utilities, travel, and finance drop sharply when unupdated because they depend on OS compatibility and live servers, whereas finished Games still play fine without frequent updates."

---

## Slide 8: Question 1 — Overall Paid vs. Free Comparison (Visual 7)
- **Visual to insert:** `figures/08_q1_paid_vs_free_overall.png`
- **On-Slide Bullet Points:**
  - **Q1:** *Are paid apps rated significantly higher than free apps?*
  - **Overall look:** Paid = **`4.30★`** (`std 0.58`) vs. Free = **`4.17★`** (`std 0.72`) → **`+0.13★`** gap.
  - **Key question:** Is this real, or driven by hidden confounders?
- **What to Say:**
  > "Now for Question 1. At first glance overall, Paid apps appear higher-rated at 4.30 stars versus 4.17 for Free apps, and more consistent. If we stopped here, we would say 'Yes.' However, remember our warning from Slide 3—so next we tested three possible confounders: Games vs. Non-Games, Store platform, and Sampling bias."

---

## Slide 9: Confounder #1 — Games vs. Non-Games Overall (Visual 8)
- **Visual to insert:** `figures/08_q1_games_vs_nongames_overall.png`
- **On-Slide Bullet Points:**
  - **Games:** **`4.30★`** (`n = 872`) vs. **Non-Games:** **`4.15★`** (`n = 1,013`) → **`+0.15★`** gap.
  - Paid apps in our dataset are heavily concentrated in Games (`64%` of Games are paid).
- **What to Say:**
  > "First, Games average 4.30 stars compared to 4.15 for Non-Games—a 0.15-star gap, even larger than the overall Paid-versus-Free gap. Because most paid apps in our dataset are games, pooling everything together mixes a category effect into a pricing effect."

---

## Slide 10: Confounder #2 — The Store Reversal (Visual 9)
- **Visual to insert:** `figures/09_q1_games_nongames_by_store_bar.png`
- **On-Slide Bullet Points:**
  - **Google Play:** Paid > Free in both Games (`4.32` vs. `4.19`) and Non-Games (`4.31` vs. `4.06`).
  - **App Store (Reversal!):** Games are tied (`4.40` vs. `4.39`), and **Free Non-Games beat Paid Non-Games (`4.29` vs. `4.12`)**!
- **What to Say:**
  > "When we split Games and Non-Games by store, we uncovered our biggest surprise: a Store Reversal. On Google Play, Paid apps beat Free in both Games and Non-Games. But on the App Store, Games are virtually tied—and in Non-Games, Free apps actually beat Paid apps by 0.17 stars! So 'Paid beats Free' is not universal across both stores."

---

## Slide 11: Confounder #3 — Sampling Bias Check (Visual 10)
- **Visual to insert:** `figures/10_q1_bias_check_random_only.png`
- **On-Slide Bullet Points:**
  - **Random Free (`4.17★`) vs. Random Paid (`4.20★`)** → gap shrinks to just **`+0.03★`**!
  - **Snowball Paid (`4.33★`)** — well-known Google Play paid games from *"Similar Apps"* — pull the overall paid average up.
  - **App Store (`100%` random):** Free (`4.32★`) slightly edges out Paid (`4.22★`).
- **What to Say:**
  > "Finally, we checked sampling bias. Because paid apps are rare on Google Play, our team used snowball sampling through 'Similar Apps' links to collect paid apps—and those tend to be popular games averaging 4.33 stars. When we look only at randomly sampled apps, Paid (4.20) and Free (4.17) are practically identical—just a 0.03-star gap. This proves why controlling for sampling and store is essential."

---

## Slide 12: Price Tiers & Category Ranking — Wrapping Up EDA (Visuals 11 & 12)
*(Keep on 1 combined slide, or split into Slide 12 & Slide 13 if you have time.)*
- **Visuals to insert:** `figures/11_q1_rating_by_price_group.png` and `figures/13_rating_by_category.png`
- **On-Slide Bullet Points:**
  - **Price Sweet Spot:** Ratings climb up to **`High` (`4.42★`)**, then dip at **`Very high` (`4.24★`)**.
  - **Category Ranking mirrors Outliers:** Top = **Music (`4.39★`, `0%` outliers)**; Bottom = **Entertainment & Sports (`3.88★`, `16.0%` outliers)** & **Travel (`3.97★`, `16.7%` outliers)**.
- **What to Say:**
  > "To wrap up EDA with two quick market insights: first, higher prices don't keep boosting ratings forever—ratings peak in the High tier at 4.42 stars and dip at Very High (4.24), where expensive apps face stricter user expectations. Second, ranking all 15 categories brings our whole EDA full circle: Music is #1 with 0% outliers, while Entertainment & Sports and Travel sit at the bottom with the highest outlier rates. Now we move to Stage 4 to test whether these patterns are statistically significant."

---

## Oral-Defense Q&A Cheat Sheet (6 Likely Professor Questions)

1. **Q: Doesn't Slide 6's steady downward trend (`4.30 → 4.15`) contradict Stage 4's weak correlation (`r = -0.10`)?**
   - *A:* "No—they explain each other! Averaging 350–550 apps per group cancels out individual noise, revealing the real `-0.15★` drop ($p < 0.001$). Meanwhile, the spread inside every group (`std = 0.61–0.74★`) is 4–5× wider than the `-0.15★` drop, so individual apps overlap heavily and `r` is weak."
2. **Q: Why didn't you delete the 92 rating outliers?**
   - *A:* "We checked them first—they are real broken or abandoned apps (e.g., 1-star apps unupdated for 10 years), not data-entry errors. Deleting them would hide real market failures and bias our averages upward."
3. **Q: Why didn't you compare Egypt vs. the US?**
   - *A:* "During preprocessing (step B3), apps appearing in both markets had their duplicate Egyptian row dropped, so the two markets hold different apps and cannot be fairly compared as countries."
4. **Q: Why does your dataset have ~40% paid apps when stores are ~95% free?**
   - *A:* "Paid apps were intentionally oversampled so we had enough paid records to compare against free apps for Question 1—we never report 40% as the true store market share."
5. **Q: Why did you zoom the y-axis on the mean bar charts (e.g., `3.8–4.5`)?**
   - *A:* "Because all group means sit between `3.8` and `4.6`, zooming makes small differences readable. We always state the zoomed range clearly in the title and pair it with the full `1–5` boxplot so nothing is misleading."
6. **Q: Is the snowball sampling bias fixable?**
   - *A:* "You can't erase collection bias after the fact, so we controlled for it by stratifying Games vs. Non-Games and Google Play vs. App Store, checking the unbiased Random-Only subset, and verifying everything formally in Stage 4."
