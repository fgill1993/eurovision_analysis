# Eurovision Points: A Data-Driven Exploration (2016–2025)

## Project Goal
Use a data-driven pipeline to understand and predict Eurovision points, and surface practical levers (lyrics, language mix, running order).

## Caveats
- Points vary by year; raw points modeled, normalisers provided for context.
- Fan proxies (`OGAE`, `MyESB`) sparse/incomplete.
- Lyrics features are basic; limited non-Latin handling.
- No audio/staging features; associations ≠ causation.
- Exploratory work, not a forecasting product.

## Methodology
- **Prep:** Clean & join results + lyrics; build `stage`, `running_order`, canonical `points/place`; add `points_share`, robust z; clean `language_combined`, derive `is_english`, `num_languages`.
- **EDA:** Winners table, yearly box plots, Spearman checks, correlation heatmap.
- **Models:** Pipeline (impute/scale/one-hot) → Random Forest with `RandomizedSearchCV`; `GroupKFold` by **Year**.
- **Clustering & Viz:** K-Means (k via silhouette), radar overlays, t-SNE maps.
- **What-if:** Sample controllable features; score with tuned RF.

## Results (Headline)
- RF on **points**: ~**0.5 R²**, **~66–70 MAE** (5-fold, grouped by year).
- Drivers: `OGAE` strongest; later **running order** helps a bit; lower **repetition** + higher **TTR** help; **monolingual** often appears in higher-scoring profiles.
- Winners aren’t one cluster; multiple viable profiles exist.
