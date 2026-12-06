# Testing, Deployment and Ethics

## Automated tests
Run with:
```
pytest -v tests/test_pipeline_and_app.py
```
The 7 tests check:
1. The saved model, metadata and chart files exist.
2. `barangay_id` is never used for predictions.
3. Single predictions return valid probabilities and a SHAP explanation.
4. Extreme Low and Severe inputs are handled correctly.
5. Invalid inputs are rejected and missing numbers are handled.
6. Batch CSV scoring works on the sample barangays.
7. The Streamlit app loads without errors.

## Model persistence
The full pipeline (preprocessing + model) is saved as `models/best_flood_pipeline.joblib`.
Reloading it gave identical predictions on all 360 test rows.

## Deployment
- Hosted on Streamlit Community Cloud, Python 3.12.
- Main file: `app.py`.
- Packages pinned in `requirements.txt` (Streamlit 1.68, scikit-learn 1.9.1, LightGBM 4.7, SHAP 0.54.1).

## Ethics and data privacy
- **Data Privacy Act (RA 10173):** no personal data is collected. Only barangay-level values are used, and uploaded CSVs are processed in the session only.
- **Fairness:** balanced class weights, Macro F1 for model choice and an error check keep dangerous Severe misses rare.
- **Transparency:** every result shows its probabilities and top reasons.
- **Synthetic data:** results are for education only and do not replace PAGASA, Project NOAH or official DRRMO advisories.
