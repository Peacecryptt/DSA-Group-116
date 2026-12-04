# Climate–Mortality Machine Learning Contribution

## Overview
This folder contains the machine-learning work for the team's climate and mortality project. The notebook compares models that predict weekly death-record counts using climate measurements and recent training-partition mortality history.

## Models
- Regularised Poisson Regression
- Distributed-Lag Poisson Regression
- Histogram-based Gradient Boosting with Poisson loss
- Training-mean baseline

## Evaluation
The corrected notebook fits models on `cleaned_climate_data.csv` and generates predictions from features built from `Test.csv`. Model settings are selected using time-ordered cross-validation within the training data only.

The current files have overlapping calendar dates. Therefore, this is a held-out record-level evaluation, not a future-period forecasting experiment. The notebook scales weekly training counts by the test-to-training record ratio. **This assumes the two files are random partitions of the same underlying records. The team should verify this split design before treating the reported metrics as final.**

Climate predictors are aggregated separately within the training and test files. Missing weekly climate summaries are interpolated within each partition. This evaluation assumes the test climate covariates are available for the held-out records and should not be described as a real-time forecast.

## Current results
See `corrected_model_comparison_metrics.csv` and `corrected_high_count_week_metrics.csv` for the full metrics.

| Model | MAE | RMSE |
|---|---:|---:|
| Gradient Boosting (Poisson) | 0.907 | 1.213 |
| Distributed-Lag Poisson | 0.995 | 1.324 |
| Regularised Poisson | 1.069 | 1.417 |
| Training-mean baseline | 1.076 | 1.426 |

Gradient Boosting has the lowest error in this evaluation. However, its average prediction for the high-count test weeks is below the observed average, so it still underestimates mortality peaks.

## Files
- `Climate_Mortality_Corrected_GitHub.ipynb` — corrected and executed notebook.
- `corrected_model_comparison_metrics.csv` — overall test metrics.
- `corrected_high_count_week_metrics.csv` — metrics for high-count test weeks.
- `corrected_weekly_test_predictions.csv` — actual and predicted weekly counts.
- `corrected_gradient_boosting_error_review.csv` — largest prediction errors and residuals.
- `corrected_actual_vs_predicted.png` — comparison plot.

## How to run
Place the notebook and both CSV datasets in the same working directory, then run all notebook cells.

Install the required packages with:

```bash
pip install -r requirements.txt
```

## Limitations and next steps
1. Verify with the team that the two CSV files are random partitions of the same source records; the count-scaling assumption depends on this.
2. For a genuine future forecasting claim, create a chronological test set whose dates are strictly later than all training dates.
3. Investigate additional predictors and possible external events that may explain high-mortality weeks.
4. Predictive associations do not establish that climate conditions caused the observed deaths.
