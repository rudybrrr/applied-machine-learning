# Energy Consumption Forecasting

One-line summary: Chronologically evaluated monthly forecasting workflow for gas, electricity, and water consumption using baselines, ETS, tuned SARIMAX models, residual checks, and 60-month forecasts.

## Problem statement

This project forecasts monthly utility consumption over time for three separate series: gas, electricity, and water. The core challenge is not just fitting a forecasting model, but designing the evaluation properly so that model selection happens on a validation window and the final test window is used only once.

## Dataset and task framing

The notebook models monthly data from `1990-01` to `2023-01` for:

- `Gas Consumption (tons)`
- `Electricity Consumption (MWh)`
- `Water Consumption (tons)`

After enforcing monthly frequency with `asfreq("MS")`, the notebook confirms that the dataset contains `397` monthly rows with no missing months.

## Workflow overview

- Parse the date index, sort the series, and enforce regular monthly frequency.
- Split the data chronologically into:
  - train: `361` months
  - validation: `24` months
  - test: `12` months
- Run train-only diagnostics to decide on transformation and differencing starting points.
- Establish naive and seasonal naive forecast baselines.
- Compare ETS and SARIMAX families on the validation split.
- Tune SARIMAX in two stages and ETS in a structured grid.
- Select final models by validation RMSE.
- Refit on train plus validation and evaluate once on the test split.
- Inspect residual diagnostics and generate 60-month forecasts with confidence intervals.

## Methods used

- Monthly frequency enforcement and split visualization
- ADF stationarity testing
- ACF and PACF diagnostics
- Series-specific transform decisions
- Naive and seasonal naive baselines
- Exponential Smoothing / ETS
- SARIMAX
- Validation-based model selection
- Residual diagnostics with Ljung-Box checks
- Forward forecasting with 95% confidence intervals

## Evaluation approach

This notebook uses the strongest evaluation discipline in the repo:

- All diagnostics that influence modeling decisions are run on training data only.
- Validation is used for model-family comparison and tuning.
- Test is used once after model selection.
- `RMSE` is the locked primary metric, with `MAE` and `MAPE` reported as secondary metrics.

This matters because forecasting quality is highly sensitive to leakage and to improper use of future periods during model selection.

## Final results and takeaways

Final selected models:

- Gas: `SARIMAX(3, 1, 3) x (2, 1, 0, 12)`
- Electricity: `SARIMAX(2, 0, 0) x (2, 1, 1, 12)`
- Water: `SARIMAX(0, 1, 1) x (2, 1, 0, 12)`

Held-out test results:

- Gas final SARIMAX: `RMSE 2.907`, `MAE 2.234`, `MAPE 8.17%`
- Electricity final SARIMAX: `RMSE 48.470`, `MAE 34.004`, `MAPE 3.12%`
- Water final SARIMAX: `RMSE 226.815`, `MAE 189.876`, `MAPE 49.27%`

The strongest outcome is the workflow itself: gas and electricity improve on simple baselines on the test split, while water remains difficult and is reported honestly as a weak series. The residual checks are also informative: gas passes the Ljung-Box checks at the reported lags, while electricity and water still show residual autocorrelation. That makes this a credible forecasting project rather than an over-smoothed success story.

## What this project demonstrates

- Proper chronological evaluation for forecasting
- Train-only diagnostics and series-specific preprocessing choices
- Baseline-first model family comparison
- Honest reporting of uneven generalization across multiple series
- A full forecasting arc from diagnostics to tuned models to forward forecasts with uncertainty

## Project files

- `energy-consumption-forecasting.ipynb` - main notebook
- `README.md` - project overview

## Related supporting material

A related presentation deck is available in `../docs/segmentation-and-forecasting-presentation.pdf` as supplementary context. The notebook is the primary artifact.
