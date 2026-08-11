# Chandra's ML Production Non-Negotiables
# v2.0 — 2026-06-20
# Reusable template. Activate when building ML systems.
# Include by reference in a project's CLAUDE.md (e.g. "ML systems: see CLAUDE_ML.md") when the project trains, serves, or evaluates models.

## ML PROJECTS
- Time-based split for temporal data — never shuffle=True
- Baseline model before any feature engineering
- Run diagnostic experiments before hyperparameter tuning
- Check SHAP top features for leakage (unique IDs, row numbers, timestamps)
- Primary metric must match the problem — AUC-PR for imbalanced, not accuracy
- SMOTE only on training fold — never validation or test
- Transformers fit on training data only — saved to GCS for serving consistency
- Calibrate model probabilities if used for thresholding
