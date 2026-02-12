# Stroke Risk Prediction from Clinical Data

Leakage-aware clinical ML workflow with calibrated probabilities and interpretable risk drivers.

## Problem
Predict patient-level stroke risk under severe class imbalance.

## Approach
Fold-wise preprocessing, logistic regression baseline, calibrated probabilities, and explainability.

## Highlights
- Fold-wise preprocessing to prevent leakage
- 5-fold evaluation with ROC-AUC/PR-AUC/F1 and threshold tuning
- Explainability via SHAP or permutation importance (CV-aligned)

## Data
Healthcare stroke dataset (`data/healthcare-dataset-stroke-data.csv`).

## Project Structure
- notebooks/ - Main workflow notebooks
- data/ - Datasets (as noted above)
- models/ - Model checkpoints (optional)
- results/ - Metrics, plots, and outputs
- assets/ - Figures for README

## How to Run
- Open `notebooks/stroke_risk_prediction.ipynb`
- Run all cells to reproduce metrics

## Status
Metrics reported in the CV are from prior runs; rerun the notebook to reproduce them.

## Results Showcase
- Recommended outputs in `results/`: ROC curve, PR curve, threshold-vs-metric plot, and feature-importance chart.
- Add final figures to `assets/` and link them in this section after reruns.
