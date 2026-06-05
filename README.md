# Stellar Classification — Kaggle Playground Series S6E6

**Kaggle Playground Series** is a monthly competition series designed for beginners and experienced practitioners alike. It uses synthetically generated datasets based on real-world problems — no medals, just learning. This edition (S6E6) is a stellar classification task using SDSS data.

Multi-class classification of celestial objects into **GALAXY**, **QSO** (quasar), and **STAR** using photometric magnitudes, redshift, spectral type, and positional data.

**Metric**: Balanced Accuracy  
**Model**: LightGBM  

## Structure

| Path | Purpose |
|------|---------|
| `data/` | train.csv, test.csv, sample_submission.csv |
| `notebooks/` | Exploration, EDA, training, tuning, and submission notebooks |
| `submissions/` | Exported prediction CSVs |
| `history/` | Milestone notes with scores and decisions |
| `utils.py` | Reusable feature engineering and evaluation helpers |

## Workflow

1. EDA & feature engineering → 2. Baseline LightGBM → 3. Optuna tuning → 4. Final model → 5. Submission
