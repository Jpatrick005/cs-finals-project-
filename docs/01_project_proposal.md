# Project Proposal

## Problem Statement
Low-lying riverine and coastal barangays in the Philippines, especially in Western Visayas, flood often during heavy 24-hour rain and high tide.
Barangay DRRMOs need a fast, explainable way to decide which barangays to prepare first before a storm.

## Chosen Dataset
- **Dataset S3 – Barangay Flood Risk** (`data/S3_barangay_flood_risk.csv`)
- 1,800 barangays × 13 columns, synthetic, provided by the instructor
- 0 missing values, 0 duplicate rows
- `barangay_id` is a label only and is not used for training

## Target Variable and ML Task
- **Target:** `flood_risk_level` (Low < Moderate < High < Severe)
- **Task:** 4-class ordinal, imbalanced multiclass classification
- **Class balance:** Low 45.0% · Moderate 30.0% · High 17.0% · Severe 8.0% (5.63 : 1 ratio)

## Target Users
- Barangay DRRMO officers checking one barangay before heavy rain
- LGU planners screening many barangays at once with a CSV file
- Disaster-preparedness coordinators who need to see why a barangay was flagged

## Planned Algorithms
1. Decision Tree (baseline)
2. k-Nearest Neighbors
3. LightGBM
4. Stacking Ensemble (Logistic Regression + kNN + Random Forest + LightGBM, with a Logistic Regression meta-learner)

The final model is chosen by 5-fold stratified CV Macro F1, not by preference.

## Platform
Web application built with **Streamlit**, deployed on **Streamlit Community Cloud**.

## Synthetic Data Disclaimer
Dataset S3 is synthetic. All results are for educational use only and must not be used for real disaster response or emergency decisions.
