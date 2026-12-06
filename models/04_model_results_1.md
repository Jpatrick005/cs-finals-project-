# Model Comparison and Results

## Models and tuning
All models were compared with the same 5-fold Stratified CV on the 1,440 training barangays, scored by Macro F1.

| Model | Tuning | Best Settings |
|---|---|---|
| Decision Tree (baseline) | Grid Search | gini, max_depth = 4, min_samples_leaf = 20, balanced |
| k-Nearest Neighbors | Grid Search | k = 11, distance-weighted, Manhattan |
| LightGBM | Randomized Search (28 tries) | 240 trees, max_depth = 3, learning_rate = 0.08, balanced |
| Stacking Ensemble | Grid Search (meta-learner) | Logistic Regression meta-learner, C = 2.0 |

## Stacking Ensemble design
Four base models (balanced Logistic Regression, tuned kNN, balanced Random Forest, tuned LightGBM) give out-of-fold class probabilities.
A Logistic Regression meta-learner combines them into the final 4 risk probabilities.

## Results (360 held-out test barangays)
| Model | CV Macro F1 | Test Accuracy | Test Macro F1 | Severe Recall | Macro ROC-AUC | QWK |
|---|---|---|---|---|---|---|
| **Stacking Ensemble (selected)** | **0.6411 ± 0.0246** | **65.28%** | **0.5897** | 68.97% | **0.8817** | **0.7932** |
| LightGBM | 0.5760 ± 0.0269 | 61.67% | 0.5489 | 62.07% | 0.8406 | 0.7335 |
| kNN | 0.4813 ± 0.0327 | 58.33% | 0.4941 | 24.14% | 0.8045 | 0.6873 |
| Decision Tree | 0.4722 ± 0.0300 | 47.78% | 0.4492 | 72.41% | 0.7253 | 0.5748 |

The Stacking Ensemble was chosen by CV score **before** the test set was opened.

## Error analysis
- 98.33% of test predictions are exact (65.28%) or one tier off (33.06%).
- 0 Severe barangays predicted Low, and 0 Low predicted Severe.
- 28 of 29 Severe barangays were flagged as Severe (20) or High (8).

## Top SHAP drivers
Drainage condition (0.257), 24-hour rainfall (0.252), elevation (0.188), flood history × rain stress (0.131), river distance (0.107), Clay soil (0.090).
