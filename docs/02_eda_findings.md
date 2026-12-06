# EDA Findings

All numbers come from `data/S3_barangay_flood_risk.csv` (1,800 barangays). Charts are in `assets/eda_01` to `assets/eda_06`.

## 1. Class imbalance
| Risk Level | Count | Share |
|---|---|---|
| Low | 810 | 45.0% |
| Moderate | 540 | 30.0% |
| High | 306 | 17.0% |
| Severe | 144 | 8.0% |

The Low-to-Severe ratio is 5.63 : 1. This is why we used stratified splitting, balanced class weights and Macro F1.

## 2. Rainfall, elevation and river distance
| Risk Level | Median Rainfall (mm) | Median Elevation (m) | Median River Distance (m) |
|---|---|---|---|
| Low | 84.0 | 26.4 | 1,094.5 |
| Moderate | 106.5 | 17.1 | 860.0 |
| High | 144.0 | 14.5 | 678.0 |
| Severe | 200.0 | 11.8 | 601.0 |

More rain, lower land and closer rivers all go with higher flood risk.

## 3. Drainage, soil and tide
- **Poor drainage:** 39.3% High + Severe (26.4% High, 12.9% Severe), vs 10.1% under Good drainage.
- **Clay soil:** 12.8% Severe rate, 3.5 times Sandy soil's 3.7%.
- **High tide during rain:** High + Severe rises from 20.9% to 31.5%.

## 4. Outliers
We counted IQR outliers (for example, 139 in population density and 48 in rainfall) but kept them.
Values like 450 mm of rain and 40,000 people/km² are realistic typhoon and city extremes, not data errors.

## 5. Correlation
Our engineered feature `flood_history_rain_stress` had the strongest correlation with the ordered flood risk level, higher than any raw feature.
