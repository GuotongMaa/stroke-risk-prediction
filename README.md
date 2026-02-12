# Stroke Risk Prediction from Clinical Data

## Objective
Estimate patient-level stroke risk under strong class imbalance and provide interpretable outputs.

## Method
- Fold-wise preprocessing to avoid leakage.
- Logistic-regression baseline with threshold tuning.
- Explainability via feature importance methods.

## Repository Structure
- `notebooks/` full workflow notebooks.
- `src/` reusable code modules.
- `results/` metrics and plots.
- `assets/` README figures.
- `models/` saved models (optional).
- `data/` local dataset directory (not versioned).

## Data Access
Use the stroke clinical dataset in local `data/`.

## Run
1. Put `healthcare-dataset-stroke-data.csv` under `data/`.
2. Run `notebooks/stroke_risk_prediction.ipynb`.
3. Export metrics and plots to `results/`.

## Result Artifacts
- ROC and PR curves
- Threshold-vs-metric analysis
- Feature-importance summary

## Validated Baseline Run
- `accuracy`: `0.7456`
- `f1`: `0.2353`
- `roc_auc`: `0.8437`
- `pr_auc`: `0.2685`
- metrics file: `results/metrics_stroke_baseline.json`
- model file: `results/artifacts/stroke_logreg.joblib`
