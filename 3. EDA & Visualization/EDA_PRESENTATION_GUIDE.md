# Presentation Master Guide: Stage 3 — Foundational EDA & Visualization (6 Slides)

**Dataset:** `apps_clean_all.csv` (`1,885` unique mobile apps, `0` missing values, all $\ge 15$ ratings)  
**Notebook:** `EDA_and_Visualization.ipynb`  
**Your Role:** Present the **6 foundational EDA slides** (data shape, skewness & log scaling, dataset composition, outlier investigation, and category landscape) that set up your teammate's deep dive into **Question 1** (*Are paid apps rated significantly higher than free apps?*) and **Question 2** (*Does how recently an app was updated relate to its rating?*).

---

## Slide 1: EDA Overview & Rating Distribution (Visual 1)
- **Visual:** `figures/01_rating_distribution_outliers.png`
- **On-Slide Bullets:**
  - Clean dataset: **1,885** unique apps (`0` missing values, all $\ge 15$ ratings).
  - **74.1%** of apps (`1,396`) are rated **`4.0★` or higher**.
  - **Strongly left-skewed (`skew = -1.69`):** Median = **`4.41★`**, Mean = **`4.22★`**, SD = **`0.67★`**.
  - **92 IQR outliers (`4.9%`)** fall below the **`2.88★`** lower fence (`Q1 = 3.95`, `Q3 = 4.67`, `IQR = 0.72`).
- **Interpretation:**
  App ratings pile up on the right (`4.0–4.8★`) with a long left tail stretching down to `1.0★`. Because those 92 low-rated apps pull the mean (`4.22★`) below the median (`4.41★`), reporting both mean and median is essential.
- **How It Connects to Q1 & Q2:**
  `rating` is the **target variable (Y)** for both Question 1 and Question 2. Understanding its left skew and 92-app tail right away determines how we compare Free vs. Paid (Q1) and Update Recency (Q2) fairly without being misled by averages alone.
- **What to Say:**
  > "Before answering our two research questions, we explored our clean dataset of 1,885 unique apps. Looking at our target variable `rating`, it is strongly left-skewed—74% of apps score 4 stars or higher, with a median of 4.41 and a mean of 4.22. The mean is lower than the median because 92 low-rated apps fall below the 2.88-star IQR fence. That meant our first job was to check whether those 92 outliers are data errors or real apps. Meanwhile, our numeric predictors had the exact opposite problem—extreme right-skewness."

---

## Slide 2: Skewness & Why We Used Log10 Scaling (Visual 2)
- **Visual:** `figures/02_log_transform_comparison.png`
- **On-Slide Bullets:**
  - **Raw `days_since_update`:** `0` to `4,726` days (median `119` days, `skew = +2.85`) → **`days_log`:** `skew = -0.19`.
  - **Raw `rating_count`:** `1,875` apps (`99.5%`) sit under `~602K` ratings (median `644`), while just **10 mega-apps** (`602K–7.23M`) stretch the axis (`skew = +25.11`) → **`rating_count_log`:** `skew = +0.41`.
  - **Log10 rule:** Every **`+1`** step = **10× larger** (`2 = 100`, `3 = 1,000`, `6 = 1,000,000`).
- **Interpretation:**
  Without log transformation, just 10 mega-apps (like *Avast Antivirus* with `7.23M` ratings) squash 99.5% of our dataset into one unreadable bar on the left. Taking $\log_{10}(x + 1)$ compresses extreme values without deleting real data and turns severely skewed variables into clean, symmetric distributions.
- **How It Connects to Q1 & Q2:**
  Directly prepares **`days_log`** (our main predictor for **Q2**) and **`rating_count_log`** (our popularity control in **Stage 4 Regression**). Without log scaling, raw `rating_count` barely correlates with rating (`r = +0.04`), whereas `rating_count_log` reveals the real relationship (`r = +0.15`).
- **What to Say:**
  > "Our numeric predictors were heavily right-skewed. On raw `rating_count` at the bottom left, 1,875 apps—99.5% of our data—have fewer than 600,000 ratings with a median of just 644, while only 10 giant apps up to 7.2 million stretch the entire x-axis and crush everything into one bar. Applying a base-10 log transform on the right spreads the data cleanly—dropping skewness from +25.1 down to +0.41 for rating count, and from +2.85 to -0.19 for days since update—making them ready for correlation and regression."

---

## Slide 3: Dataset Composition & Early Warning Sign (Visual 3)
- **Visual:** `figures/03_dataset_composition.png`
- **On-Slide Bullets:**
  - **Update Recency (`update_group`):** Well balanced across all 4 groups (`345–556` apps each; `29.5%` unupdated > 1 year).
  - **Price Tiers (`price_group`):** `60.3%` Free (`1,137`) / `39.7%` Paid (`748`) *(intentionally oversampled, not real ~3–5% market share)*.
  - **Categories (`category_clean`):** **`Games` = `872` apps (`46.3%`)** — over 6× bigger than #2 (`Tools & Utilities`, `133`).
- **Interpretation:**
  All four chronological update groups have strong, balanced sample sizes, while the category breakdown immediately reveals a major imbalance: nearly half of our entire dataset consists of `Games`.
- **How It Connects to Q1 & Q2:**
  - Confirms **Q2** has reliable sample sizes across all 4 update-recency groups (`Within a month` to `Over a year`).
  - Gives an early warning for **Q1**: because `Games` makes up `46.3%` of all apps (and most paid apps in our sample are games), we **must** separate Games from Non-Games later so category mix doesn't disguise itself as a Paid vs. Free effect.
- **What to Say:**
  > "Here is what makes up our 1,885 apps. Top left, our four update-recency groups are well balanced with 345 to 556 apps each, which gives us a strong base for Question 2. Top right, our dataset is 60% free and 40% paid because paid apps were intentionally oversampled—not because 40% of real store apps are paid. Most importantly, at the bottom, Games alone represent 46% of the entire dataset—872 apps—warning us early that we must control for Games versus Non-Games when analyzing Question 1."

---

## Slide 4: Why Do Those 92 Rating Outliers Exist? (Visual 4A)
- **Visual:** `figures/04b_why_outliers_exist.png`
- **On-Slide Bullets:**
  - **Free vs. Paid:** Free apps have **>2× the outlier rate** (`6.2%` vs. `2.9%`; **76%** of all outliers are Free).
  - **Non-Games vs. Games:** Non-Games have **nearly 4× the outlier rate** (`7.4%` vs. `1.9%`; **81.5%** of outliers are Non-Games).
  - **Update Recency:** **67%** of outliers haven't been updated in `3+ months` (median `194` days old vs. `117` days for normal apps).
  - **Popularity (`Median Rating Count`):** Outliers have **5× fewer ratings** (`136` vs. `688` for normal apps).
- **Interpretation:**
  Inspecting real examples (e.g., *Voice Remover* at `1.00★`, unupdated for `4,043` days; *avplayer* at `1.00★`, `3,471` days) proves these 92 outliers are **real broken or abandoned apps—not data-entry errors**. They concentrate in small, niche, free Non-Game apps where bad apps rarely grow popular and a small wave of angry users easily drags ratings below `2.88★`.
- **How It Connects to Q1 & Q2:**
  - **Connects to Q1:** Explains why Free apps look lower-rated overall—Free apps carry **76% of the low-rating tail** (`6.2%` outlier rate vs. `2.9%` Paid).
  - **Connects to Q2:** Shows that **67% of broken/1–2 star outliers** haven't been updated in 3+ months, hinting that neglected apps break over time.
- **What to Say:**
  > "Instead of blindly deleting the 92 outliers, we investigated who they are. First, checking real examples like 'Voice Remover'—1 star, last updated over 4,000 days ago—confirmed these are real broken or abandoned apps, not data mistakes, so we kept them. Second, they follow a clear profile: Free apps have twice the outlier rate of Paid apps, Non-Games have nearly four times the rate of Games, and on the right panel, typical outlier apps have only 136 ratings compared to 688 for normal apps—five times fewer—because bad apps rarely grow popular and smaller apps are much more easily dragged down by negative reviews."

---

## Slide 5: Which Categories Drive the Outliers? (Visual 4B)
- **Visual:** `figures/04c_outlier_rate_by_category.png`
- **On-Slide Bullets:**
  - Dashed benchmark line = **`4.9%`** overall average outlier rate (`92 / 1,885`).
  - **Above average (most outliers):** Travel & Navigation (**`16.7%`**), Entertainment & Sports (**`16.0%`**), Shopping & Food (**`10.0%`**), Lifestyle (**`9.7%`**).
  - **Below average (cleanest):** Music (**`0.0%`** — zero outliers!), Games (**`1.9%`**), Personalization (**`2.2%`**), Health & Medical (**`3.4%`**), Education (**`4.7%`**).
- **Interpretation:**
  Using **rates (%)** instead of raw counts avoids a huge trap: `Games` has 17 outliers only because there are 872 games—its actual outlier rate is just **`1.9%` (2nd lowest)**! Real-world service, booking, and streaming categories exceed the `4.9%` benchmark by over **3×** because when a flight booking, delivery, or stream fails, users immediately leave 1-star reviews.
- **How It Connects to Q1 & Q2:**
  - **Connects to Q1:** Proves that the low-rating tail lives inside **Non-Game service categories** (which are overwhelmingly Free!), NOT Games (where most Paid apps live).
  - **Connects to Q2:** Service/streaming apps depend on live servers and OS updates—foreshadowing why **Non-Games** lose ratings sharply when unupdated while **Games** stay flat!
- **What to Say:**
  > "Zooming into all 15 exact categories prevented a raw-count trap. Games has 17 outliers only because there are 872 games—its actual rate is just 1.9%, the second lowest! Remember the dashed line at 4.9% is the overall average: shorter bars to the left like Music at 0% and Games at 1.9% are the cleanest categories, while longer bars to the right—Travel & Navigation at 16.7% and Entertainment & Sports at 16%—have over three times the average outlier rate because service and streaming failures trigger instant 1-star reviews."

---

## Slide 6: Mean App Rating by Category (Visual 12)
- **Visual:** `figures/13_rating_by_category.png`
- **On-Slide Bullets:**
  - Dashed line = **`4.22★`** overall mean (`Zoomed x-axis: 3.5 to 4.6`).
  - **Highest-rated:** Music (**`4.39★`**), Health & Medical (**`4.35★`**), Personalization (**`4.33★`**), Education (**`4.30★`**), Games (**`4.30★`**).
  - **Lowest-rated:** Entertainment & Sports (**`3.88★`**), Travel & Navigation (**`3.97★`**), Social (**`4.02★`**) — a **`0.51★`** gap from top to bottom.
- **Interpretation:**
  Category averages mirror Slide 5's outlier rates almost 1-to-1: **Music (`4.39★`)** had `0.0%` outliers, while **Entertainment & Sports (`3.88★`)** and **Travel & Navigation (`3.97★`)** had the two highest outlier rates (`16.0%` and `16.7%`).
- **How It Connects to Q1 & Q2 (Handoff to Teammate):**
  Because **`Games`** is both **46.3% of our dataset** (Slide 3) and **rated well above average (`4.30★`, only `1.9%` outliers)**, any analysis of **Q1 (Paid vs. Free)** or **Q2 (Update Recency)** that ignores category mix will be biased—directly setting up our teammate's stratified comparisons and regression models!
- **What to Say:**
  > "Finally, ranking all 15 categories by mean rating brings our entire EDA full circle—it is an exact mirror image of Slide 5. Music is #1 at 4.39 stars with zero outliers, while Entertainment & Sports and Travel sit at the bottom at 3.88 and 3.97 stars with the highest outlier rates—over half a star lower. Notice also that Games sits well above the 4.22 average at 4.30 stars while making up 46% of our data. With that foundation clear, my teammate will now take over Question 1 and Question 2 with their targeted visuals, statistical tests, and regression models."

---

## What Did We Actually Benefit from Investigating the 92 Outliers?
If the professor asks *"Why did you spend two slides on outliers—what did you gain from knowing that?"*, you have **4 strong, concrete answers**:

1. **Made the Right Data-Integrity Decision (Keep, Don't Delete):** Proved the 92 low-rated apps are **real broken/abandoned apps**, not data errors—deleting them would have hidden real bad apps and artificially inflated our averages.
2. **Explained Skewness & Guided Our Metrics:** Proved why `rating` is left-skewed (`-1.69`) and why Mean (`4.22★`) sits below Median (`4.41★`), justifying reporting medians alongside means and using non-parametric Chi-Square tests in Stage 4.
3. **Uncovered a Key Confounder for Question 1:** Proved **81.5% of outliers are Non-Games** and **76% are Free**—showing that Free apps' lower overall average is dragged down by free service/streaming apps (`Travel 16.7%`, `Entertainment 16.0%`), not because paid apps are universally better.
4. **Explained the Mechanism Behind Question 2:** Proved **67% of outliers** haven't been updated in `3+ months` and concentrate in live-service Non-Game categories—explaining *why* Non-Game apps lose ratings when unupdated (`-0.26★`) while finished Games (`1.9%` outliers) barely drop (`-0.06★`).

---

## Complete Q&A Study Sheet (All Your Questions & Likely Professor Questions)

1. **Q: Why does skewness need to be fixed, and why use BOTH Log10 and Z-score normalization?**
   - **Memory hook:** **Log fixes the *shape* (skewness); Z-score fixes the *scale* (units).**
   - Extreme skewness (like `rating_count` `skew = +25.1`) lets 10 mega-apps crush 99.5% of apps together, making plots unreadable and distorting correlations (`+0.04` raw → `+0.15` after log) and regression lines.
   - **Log10 ($\log_{10}(x + 1)$)** compresses extreme right tails without deleting real data (dropping skew to `-0.19` and `+0.41`).
   - **Z-score ($z = \frac{x - \text{mean}}{\text{SD}}$)** then puts every log column onto the exact same scale (`mean = 0`, `SD = 1`) so regression coefficients can be compared fairly across different units (days vs. EGP vs. rating counts).

2. **Q: On Slide 2, do 1,875 apps have 500K ratings?**
   - **No!** The first bar covers **everything from `15` up to `~602K` ratings**—meaning `1,875` apps (`99.5%`) sit *below* `602K` (with a typical median of just **`644`** ratings), while only **`10` mega-apps** sit above `602K` (up to `7.23M`), stretching the entire axis.

3. **Q: Why did you add `+ 1` inside `log10(x + 1)`?**
   - Because $\log_{10}(0)$ is undefined, and freshly updated apps have `days_since_update = 0` (and free apps have `price_egp = 0`). Adding `+1` cleanly maps `0 → 0`.

4. **Q: Why do outlier apps have 5× fewer ratings (`136` vs. `688`) on Slide 4?**
   - **Two simple reasons (restaurant analogy):** (1) **Small numbers are fragile**—30 angry 1-star reviews barely dent an app with 1,000 ratings, but they crash an app with 100 ratings; (2) **Bad apps don't grow popular**—users avoid downloading 1–2 star apps, so they stay small while good apps accumulate hundreds or thousands of ratings.

5. **Q: On Slide 5, does below `4.9%` mean those categories are outliers?**
   - **No—the opposite!** Each bar is the **% of outliers inside that category**, and the `4.9%` dashed line is simply the **overall dataset average** (`92 / 1,885`). Shorter bars to the **left** of `4.9%` (Music `0%`, Games `1.9%`) are the **cleanest** categories; longer bars to the **right** (`Travel 16.7%`, `Entertainment 16.0%`) have the **most** bad outliers.

6. **Q: Why didn't you compare Egypt vs. the US?**
   - During preprocessing (step B3), apps appearing in both markets had their duplicate Egyptian row dropped, so the two markets hold different apps and cannot be fairly compared as countries.

7. **Q: Why does the dataset have ~40% paid apps when real app stores are ~95% free?**
   - Paid apps were **intentionally oversampled** so we had enough paid records to test Question 1 reliably—we never claim 40% is the real store market share.

8. **Q: Why did you zoom the x-axis (`3.5` to `4.6`) on Slide 6?**
   - On a `0–5` scale, all 15 category averages look almost identical even though a `0.51★` gap (`3.88★` vs. `4.39★`) is huge in app stores. We label `(Zoomed Scale: 3.5 to 4.6)` explicitly in the title and print exact numbers on every bar so nothing is misleading.
