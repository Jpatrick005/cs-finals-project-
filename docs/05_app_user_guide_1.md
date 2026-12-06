# App User Guide

Live app: https://barangay-flood-risk-ml-12426.streamlit.app/

> Educational use only. Dataset S3 is synthetic. Do not use for real emergency decisions.

## Tab 1 – Barangay Risk Assessment
1. Enter the 11 barangay inputs, or click a demo preset: **Low-Risk Upland Barangay**, **Moderate Urban Barangay** or **Severe Coastal Typhoon Scenario**.
2. Click **Assess Barangay Flood Risk**.
3. Read the result: a color-coded risk card, the probability of each risk level, a SHAP chart and 5 plain-language reasons.

## Tab 2 – Batch CSV Screening
1. Click **Download Sample CSV** to get the 10-barangay template.
2. Upload your CSV with the same columns.
3. Read the risk counts, filter by level (for example, High and Severe) and click **Download** to save the results.

If the file has a missing column, text in a number field, or an unknown soil type, the app shows a clear error message instead of crashing.

## Tab 3 – Flood Trends & EDA Insights
Dataset summary numbers and the 6 EDA charts with short takeaways.

## Tab 4 – About Model, Metrics & Ethics
The algorithm used, the dataset source, test metrics, the 4-model comparison, per-class results, SHAP charts, and the privacy and disclaimer notes.

## Input ranges
| Input | Allowed Range |
|---|---|
| Elevation (m) | 0 – 500 |
| Distance to river (m) | 0 – 50,000 |
| Distance to coast (m) | 0 – 100,000 |
| 24-hour rainfall (mm) | 0 – 1,000 |
| Impervious surface ratio | 0 – 1 |
| Population density (per km²) | 0 – 100,000 |
| Slope (degrees) | 0 – 90 |
| High tide during rain | 0 or 1 |
| Past floods (5 years) | 0 – 50 |
| Drainage condition | Good / Fair / Poor |
| Soil type | Clay / Loam / Sandy |
