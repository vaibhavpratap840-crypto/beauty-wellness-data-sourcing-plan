# Week 2: Data Identification, Sourcing Strategy & Initial Analysis Planning (Beauty & Wellness)

This repository contains my Week 2 Data Science Internship deliverable focused on identifying public data sources, designing a structured collection strategy, assessing data quality, and planning initial Exploratory Data Analysis (EDA) for **First-Time D2C Skincare Buyer Retention**.

## Files Included
- `Week2_Beauty_Wellness_Data_Sourcing_Plan-v3.docx` – Complete Week 2 report covering Week 1 hypothesis alignment, public dataset/API evaluation, a 4-step collection pipeline, data quality & relevance assessment, a starter Pandas cleaning script, and a 6-chart EDA and statistical testing plan.

## Public Data Sources Evaluated
1. **Sephora Products & Skincare Reviews (Kaggle)** – Product catalog, ratings, prices, `skin_type`, and full review text.
2. **Amazon Beauty & Personal Care Reviews (UCSD)** – Verified purchase reviews with `user_id` and timestamps for repeat-purchase analysis.
3. **Open Beauty Facts API** – Free REST API and CSV dumps with barcodes, categories, and INCI ingredient lists.
4. **EU CosIng Database** – Official European Commission database mapping INCI ingredients to functions (actives, humectants, fragrances, allergens).
5. **FDA CAERS Reports** – Public quarterly reports of consumer skin reactions and cosmetic safety complaints.
6. **Reddit API** (`r/SkincareAddiction`, `r/IndianSkincareAddicts`) – Community discussions on skincare routines, repurchases, and churn reasons.
7. **Google Trends (`pytrends`)** – Weekly search interest (0–100 scale) for tracking seasonal skincare demand.

## Week 1 Hypotheses Mapped
- **H1 (Repurchase Cycle):** Tracking 30–60 day skincare reorder drop-offs using repeat-user timestamps.
- **H2 (Skin-Type & Ingredient Mismatch):** Checking whether fragrance or alcohol triggers higher 1–2 star review rates for Sensitive and Oily skin types.
- **H3 (Price & Discount Effect):** Comparing rating stability and repeat-buyer rates across budget, mid-range, and luxury tiers.
- **H4 (Category Stickiness):** Comparing daily staples (cleansers, moisturizers, sunscreens) against occasional products (masks, peels).

## Planned Cleaning & EDA Workflow
- **Data Cleaning (Pandas):** Deduplication, datetime parsing, median/category-based missing value imputation, text & INCI normalization, outlier checks (IQR), and starter feature engineering (`is_low_rating`, `contains_fragrance`, `price_tier`).
- **Statistical Methods:** Descriptive summaries, Mann-Whitney U / t-tests, Chi-Square tests, Pearson & Spearman correlations, and cohort retention tracking.
- **Planned Visualizations:** Rating/price histograms with KDE, category box plots, cohort retention heatmap, fragrance vs. low-rating grouped bar chart, price vs. rating scatter plot, and a correlation matrix heatmap.

## Tools & Libraries Planned
- Python 3
- Pandas, NumPy, SciPy
- Matplotlib, Seaborn
- Requests / Public APIs (`pytrends`)
