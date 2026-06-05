# Stellar Classification — Playground Series S6E6

## Objectives (in order)

1. **Exploratory Data Analysis**  
   Understand feature distributions, class balance, correlations, and pairwise separability. Identify key predictive signals (color indices, redshift, spectral type).

2. **Feature Engineering**  
   - Color indices: `u-g`, `g-r`, `r-i`, `i-z`  
   - Cyclical encoding for `alpha` (RA)  
   - Encode `spectral_type` and `galaxy_population`  
   - Drop `id`

3. **Baseline Model**  
   LightGBM with `StratifiedKFold` (5 folds). Evaluate with `balanced_accuracy`. Log first score.

4. **Hyperparameter Tuning**  
   Optuna search over LightGBM params (learning_rate, num_leaves, min_child_samples, subsample, colsample_bytree, reg_lambda, reg_alpha).

5. **Feature Selection / Ablation**  
   Permutation importance, SHAP analysis, and iterative feature drops to understand what matters most.

6. **Final Model & Submission**  
   Retrain on full train set with best params. Predict test set. Export `submissions/submission.csv`.

7. **Post-mortem**  
   Summarize what worked, what didn't, ideas for future improvement.
