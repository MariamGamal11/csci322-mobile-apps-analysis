# CSCI322 Data Analysis Project — Mobile Apps (Egypt & US Markets)

An end-to-end data analysis project comparing **App Store** and **Google Play** mobile apps across the Egyptian and US markets.

## Research Questions
1. **Paid vs. Free Ratings:** Are paid apps rated significantly higher than free apps?
2. **Update Recency vs. Rating:** Does how recently an app was updated relate to its rating?

## Repository Structure

```text
csci322-mobile-apps-analysis/
├── README.md
├── DATA_CARD.md                          # Dataset documentation, sampling & limitations
├── 0. Final Datasets/                    # Collected raw datasets (4,000 rows)
│   ├── us_market_apps.csv
│   ├── egypt_market_apps.csv
│   └── combined_markets_apps_egp.csv
├── 1. Data Gathering/                    # Sitemap sampling & scraping notebooks (4 notebooks)
│   ├── 1_make_app_lists.ipynb
│   ├── 2_collect_app_store.ipynb
│   ├── 3_collect_google_play.ipynb
│   └── 4_build_datasets.ipynb
├── 2. Data Preprocessing/                # Cleaning, integration, reduction & transformation
│   ├── A_Data Cleaning/                  # A1–A9
│   ├── B_Data Integration/               # B1–B4
│   ├── C_Data Reduction/                 # C1–C2
│   ├── D_Data Transformation/            # D1–D4
│   ├── E_Final Check/                    # E1–E2
│   └── Preprocessed Data/Final/          # Clean final datasets (1,885 apps, 0 nulls)
├── 3. EDA & Visualization/               # Univariate, Outlier, Bivariate & Multivariate EDA
│   ├── EDA_and_Visualization.ipynb
│   ├── EDA_AND_VISUALIZATION_DOCS.md
│   └── apps_clean_all.csv
└── 4. Analysis & Modeling/               # Chi-Square, Correlation, Regression & Learning Curve
    ├── Analysis_and_Modeling.ipynb
    ├── ANALYSIS_AND_MODELING_DOCS.md
    └── figures/                          # High-resolution charts for report & presentation
```

## Key Dataset Facts
- **Collected:** 4,000 rows (2,000 US + 2,000 Egypt) across Apple App Store and Google Play.
- **After Preprocessing:** 1,885 unique apps with ≥ 15 ratings and zero missing values (`1,137` Free / `748` Paid; `1,346` Google Play / `539` App Store).
- See [DATA_CARD.md](DATA_CARD.md) for full sampling details and documented limitations.
