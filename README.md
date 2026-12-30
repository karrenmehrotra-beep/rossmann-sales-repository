# Rossmann Sales Forecasting

Forecasting 6 weeks of daily sales for 1,115 stores, built on Databricks.

## Results (RMSPE, lower is better)

| Model | Test RMSPE |
|---|---|
| Baseline (store, weekday, promo average) | 0.1468 |
| LightGBM | 0.1327 |
| Tuned LightGBM (31 leaves) | 0.1264 |

![Forecast vs actual](forecast_vs_actual.png)

## Approach
- Time-based train, validation and test split
- LightGBM on log sales with calendar, promo and store features
- Excluded `Customers`, as it is unknown at forecast time
- Experiments tracked with MLflow
- Databricks job with a champion vs challenger check

## Files
- `rossmann.ipynb`: exploration, baseline and modelling
- `train_pipeline.ipynb`: training pipeline run as a job

## Data
[Kaggle: Rossmann Store Sales](https://www.kaggle.com/c/rossmann-store-sales) (not included in this repo)
