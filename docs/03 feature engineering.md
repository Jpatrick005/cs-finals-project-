# Feature Engineering & Preprocessing

## Why we engineered features
Our EDA showed that flood risk depends on combinations of factors, not single columns.
Heavy rain is worse on low land, paved ground increases runoff, and high tide matters most near the coast.
So we built 9 new features from the 11 raw inputs.

## The 9 engineered features (`src/features.py` → `FloodFeatureEngineer`)

| Feature | Formula | Reason |
|---|---|---|
| `min_water_dist_m` | min(river distance, coast distance) | Nearest water body of either kind |
| `log_pop_density` | log(1 + population density) | Density is very skewed |
| `log_river_dist` | log(1 + river distance) | Distance is right-skewed |
| `log_coast_dist` | log(1 + coast distance) | Distance is right-skewed |
| `coastal_surge_exposure` | high tide ÷ (coast km + 0.5) | Tide matters most near the sea |
| `rain_per_elevation` | rainfall ÷ (elevation + 1) | Heavy rain on low land is worse |
| `runoff_index` | rainfall × impervious ratio | Paved ground sends more water to the surface |
| `lowland_flatness` | 1 ÷ ((elevation + 1)(slope + 0.5)) | Low, flat land holds water |
| `flood_history_rain_stress` | (past floods + 1) × rainfall ÷ 100 | Places that flooded before plus heavy rain |

`flood_history_rain_stress` had the strongest correlation with flood risk, higher than any raw feature.

## Preprocessing pipeline
- `barangay_id` is dropped from model inputs (it is only a label).
- Numeric features: median imputer + `StandardScaler`.
- `drainage_condition`: ordinal encoding (Good = 0, Fair = 1, Poor = 2).
- `soil_type`: one-hot encoding (Clay, Loam, Sandy).
- Final result: 22 model features per barangay.

## Preventing data leakage
- Stratified 80/20 split: 1,440 training and 360 test barangays (`random_state=42`).
- All preprocessing sits inside a scikit-learn `Pipeline`, so it is fit only on the training part of each of the 5 CV folds.
- Class imbalance is handled with `class_weight="balanced"` instead of oversampling, so no copied rows leak across folds.

## Ablation result (5-fold CV Macro F1, training set)

| Model | Raw Features | With Engineered Features | Change |
|---|---|---|---|
| LightGBM (balanced) | 0.5461 | 0.5643 | +0.0182 |
| Logistic Regression (balanced) | 0.6117 | 0.6163 | +0.0046 |
