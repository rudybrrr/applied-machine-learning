# House Price Regression

One-line summary: Log-target house price regression pipeline combining mixed-feature preprocessing, lightweight feature engineering, and comparison between regularized linear and ensemble models.

## Problem statement

This project estimates house sale prices from structured tabular features such as area, room counts, city, and renovation status. The goal is to build a regression workflow that handles mixed feature types cleanly and compares simpler linear models against more flexible tree-based models.

## Dataset and task framing

The notebook uses a housing dataset with `545` rows and these core fields:

- `City`
- `House Area (sqm)`
- `No. of Bedrooms`
- `No. of Toilets`
- `Stories`
- `Renovation Status`
- `Price ($)`

The notebook removes `House ID`, confirms there are no missing values, and treats a few high-price or high-area records as valid extreme observations rather than invalid outliers.

## Workflow overview

- Inspect distributions, category frequencies, correlations, and key feature-target relationships.
- Remove the ID column and confirm data quality.
- Log-transform the target price.
- Engineer `Area per Bedroom`, `Toilets per Bedroom`, and `Total Rooms`.
- Build a mixed preprocessing pipeline with scaled numeric features, one-hot encoded city values, and ordinal renovation status.
- Compare baseline regressors with 5-fold cross-validation.
- Tune Ridge and Random Forest.
- Evaluate final models on the held-out test set on both log and original price scales.
- Inspect the final Random Forest with feature importance and residual analysis.

## Methods used

- Target log transform
- ColumnTransformer
- StandardScaler
- OneHotEncoder
- OrdinalEncoder
- Linear Regression
- Ridge
- Lasso
- Decision Tree Regressor
- Random Forest Regressor
- KFold cross-validation
- GridSearchCV and RandomizedSearchCV

## Evaluation approach

The notebook uses `RMSE`, `MAE`, and `R2` during cross-validation on the log-transformed target, then reports the final test metrics both on the log scale and back on the original price scale. It also reports `MAPE` on the original scale to make the size of the remaining error easier to interpret.

## Final results and takeaways

The tuned Random Forest is the best final model, although it only slightly outperforms tuned Ridge. On the original price scale, the Random Forest reaches:

- RMSE: `158,688`
- MAE: `114,469`
- R2: `0.502`
- MAPE: `24.16%`

This is not a standout benchmark result, but the workflow is technically sound. The project is best presented as a careful regression pipeline with explicit preprocessing, useful feature engineering, and interpretable outputs. The final feature importance ranking is led by `House Area (sqm)`, followed by engineered size-related features and renovation status.

## What this project demonstrates

- Clean preprocessing for mixed numeric and categorical tabular data
- Sensible use of a log target in a skewed pricing problem
- Comparison between regularized linear models and tree ensembles
- Use of feature importance and residual plots to make the model behavior easier to explain

## Project files

- `house-price-regression.ipynb` - main notebook
- `README.md` - project overview

## Related supporting material

A related presentation deck is available in `../docs/classification-and-regression-presentation.pdf` as supplementary context. The notebook is the primary artifact.
