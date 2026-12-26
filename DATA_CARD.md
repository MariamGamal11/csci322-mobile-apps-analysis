# Data Card: Mobile Apps in the Egyptian and US Markets

Course: CSCI322 Data Analysis. Collected 25 December 2026, 13:24 to 15:06 UTC.
One row is one app, in one store, in one market.

## 1. The three datasets

| File (in `0. Final Datasets/`) | Rows | Paid | Free | Unrated |
|---|---|---|---|---|
| `us_market_apps.csv` | 2,000 | 750 | 1,250 | 0 |
| `egypt_market_apps.csv` | 2,000 | 750 | 1,250 | 233 (all paid) |
| `combined_markets_apps_egp.csv` | 4,000 | 1,500 | 2,500 | 233 |

The combined file is the first two files stacked. It holds 3,396 different apps, because 604 apps appear in both markets.

### Rows by store

| Market | Store | Free | Paid, rated | Paid, unrated |
|---|---|---|---|---|
| US | App Store | 625 | 375 | 0 |
| US | Google Play | 625 | 375 | 0 |
| Egypt | App Store | 897 | 197 | 117 |
| Egypt | Google Play | 353 | 320 | 116 |

## 2. Sources and method

| | App Store | Google Play |
|---|---|---|
| App list | Official sitemap (apps.apple.com) | Official sitemap (play.google.com) |
| App details | iTunes lookup service, JSON | App page HTML, with requests and BeautifulSoup |
| Market | `country=us` / `country=eg` | `gl=us` / `gl=eg` |
| Notebook (in `1. Data Gathering/`) | `2_collect_app_store.ipynb` | `3_collect_google_play.ipynb` |

Search pages were not used, because both stores exclude them in robots.txt. `1_make_app_lists.ipynb` makes the random lists and `4_build_datasets.ipynb` builds the final files.

The notebooks are simplified versions with the same logic. The data was collected with the original scripts in `archive_py/used_for_collection`, which also ran pages in parallel and could resume after a stop. Notebook 4 rebuilds the three final files exactly.

## 3. Sampling

1. **Random sample.** Sitemap files were chosen at random (seed 322), their app ids were shuffled, and apps were checked in that order. IDs checked: 36,400 (App Store US), 103,600 (App Store Egypt), 15,300 (Google Play).
2. **Snowball sample, Google Play paid apps only.** Random search found very few, so we started from paid apps in the random sample and followed "similar apps" links (5,838 apps visited). The `sampling` column marks these rows: 322 in the US and 431 in Egypt.
3. **Fixed quotas.** The target was 625 free and 375 paid per store and market. Where a store ran short, rated apps from the other store filled the gap, then unrated paid apps (limit 500).

**Paid apps are oversampled.** They are 37.5% of rows here, but 42matters reports about 4.9% for the App Store and 2.9% for Google Play. Never report our paid share as the market's.

## 4. Columns

| Column | Meaning |
|---|---|
| `app_id`, `app_name`, `developer` | Store identifier, title and developer. Read `app_id` as text |
| `store`, `market` | App Store / Google Play; US / EG |
| `category` | The store's own label. The two stores use different labels |
| `free` | True if the price is 0. In-app purchases are not recorded |
| `price_original`, `currency` | Price as listed (USD or EGP) |
| `price_egp` | US price x 54; Egyptian prices are already in EGP |
| `rating`, `rating_count` | Average rating (1 to 5) and number of ratings |
| `installs` | Install bracket, Google Play only |
| `content_rating` | Age rating |
| `last_updated`, `days_since_update` | Last update, and days from then to collection |
| `released` | First release date, App Store only |
| `sampling` | `random` or `snowball` |
| `url`, `scraped_at` | Page address, and collection time (UTC) |

## 5. Checks passed

- No app is repeated within the same store and market.
- Every row has a price, an EGP price and an update date; no update date is in the future.
- US prices equal the original x 54, and Egyptian prices are unchanged.
- On the first build, all 2,240 App Store rows were live with matching names, and so were 90 randomly chosen Google Play rows.

## 6. Limitations

- **Few ratings:** 1,122 rows have only 1 to 4 ratings. During preprocessing (step A7) we keep only the apps with 15 or more ratings.
- **Unrated apps:** 233 paid Egyptian rows cannot be used for rating questions, which leaves 517.
- **Repeated apps:** 604 apps are in both markets, so rows in the combined file are not fully independent.
- **Snowball bias:** snowball apps tend to be better known than random ones. They are also mostly games (about 91% of the snowball paid apps after cleaning, against 31% of the random ones), so never say that most paid apps in the stores are games.
- **Store balance:** Egypt's free apps are mostly from the App Store (897 of 1,250).
- **Google rating counts** look worldwide rather than per country. On the page we compared (Minecraft), the count matched in both markets while the rating differed.
- **Small rule change:** about the first 2,100 random and 290 snowball Google Play apps were checked with a minimum of 5 ratings, before the rule became 1.
- **Reproducibility:** the seed fixes the random order, but stores change daily, so a rerun will not return identical data.

Paid-share source: https://data.42matters.com/google-play-statistics-and-trends and https://data.42matters.com/ios-apple-app-store-statistics-and-trends

## 7. The clean dataset (after preprocessing)

Files in `2. Data Preprocessing/Preprocessed Data/Final/`:

| File | Rows | Paid | Free |
|---|---|---|---|
| `apps_clean_all.csv` (main file) | 1,885 | 748 | 1,137 |
| `apps_clean_us.csv` | 1,298 | 506 | 792 |
| `apps_clean_egypt.csv` | 587 | 242 | 345 |

Each file has 20 columns, no missing values and one row per app. Every app has at least 15 ratings. The meaning of each column is in the notebook `E2 Final Files.ipynb`.

**Rows removed (2,115):** 195 repeated apps without an Egyptian rating (A4), 38 other apps without a rating (A5), 1,583 apps with fewer than 15 ratings (A7), and the Egyptian row of 299 apps that were in both markets (B3).

**Extra limitations after cleaning:** the two markets now contain different apps, so they can't be compared as countries. Of Egypt's 242 paid apps, 229 are from Google Play and 93% are games.
