# Voltage History and Household Electricity Forecasting

## Research Question
Can historical voltage measurements improve 24-hour household electricity demand predictions without using future observations?

## Dataset
https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption

Minute-level measurements are converted into hourly averages. The target variable is `Global_active_power` (kW).

## Analysis
- Voltage–demand relationships and seasonal patterns
- ADF, KPSS, ACF, PACF and differencing
- Five traditional forecasting benchmarks
- ARIMA, SARIMA and SARIMAX modelling
- LightGBM with voltage-feature ablation experiments
- TimesFM 2.5 foundation model forecasting

## Forecast Evaluation
The notebook uses 28 days for validation and the final 14 days for testing, with rolling 24-hour forecasts.

Performance is examined using MAE, RMSE, bias, prediction intervals, peak-demand errors and forecast-horizon analysis.

## Running the Notebook
1. Open `24145345.ipynb` in Google Colab.
2. Download `household_power_consumption.txt` from UCI and upload it to `/content/`.
3. Execute all cells sequentially.
4. Review the generated forecasts, graphs and comparison tables.

## Outputs
The notebook generates `final_model_comparison.csv`, `hourly_test_forecasts.csv` and diagnostic visualisations.

## Aim
To evaluate whether historical voltage measurements provide meaningful forecasting improvements compared with conventional statistical and machine-learning methods.
