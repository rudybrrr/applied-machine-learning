# Factory Machine Status Classification

One-line summary: Binary fault detection workflow using tuned tree-based models and minority-class evaluation to predict factory machine status from process and wear signals.

## Problem statement

This project predicts whether a machine is operating normally or faultily based on process conditions and wear-related variables. The task is treated as a binary classification problem with a heavily imbalanced target, so the evaluation focuses on the faulty class rather than on accuracy alone.

## Dataset and task framing

The notebook works with a tabular dataset of `20,000` rows containing:

- `Quality`
- `Ambient T (C)`
- `Process T (C)`
- `Rotation Speed (rpm)`
- `Torque (Nm)`
- `Tool Wear (min)`
- `Machine Status`

After dropping rows with missing `Quality`, the working dataset contains `19,009` rows. The target is `Machine Status`, where the faulty class represents `3.39%` of the data.

## Workflow overview

- Inspect the data shape, missing values, and class balance.
- Drop rows with missing `Quality`.
- Remove non-predictive ID columns.
- Ordinally encode the quality feature.
- Median-impute remaining numeric gaps after the train-test split.
- Standard-scale the prepared features.
- Compare baseline models with 5-fold stratified cross-validation.
- Tune the strongest candidates and evaluate them on a held-out test set.
- Inspect the final model through a confusion matrix, classification report, ROC and PR curves, and feature importance.

## Methods used

- Median imputation for numeric gaps
- StandardScaler
- Logistic Regression
- KNN
- Decision Tree
- Random Forest
- SVM with RBF kernel
- StratifiedKFold cross-validation
- RandomizedSearchCV and GridSearchCV

## Evaluation approach

Because the target is imbalanced, the notebook uses `F1`, `precision`, `recall`, and `accuracy` instead of relying on accuracy alone. Model selection and tuning focus on `F1` for the positive class. Final test-set results are also compared against a dummy most-frequent baseline.

## Final results and takeaways

The best final model is a tuned Random Forest. On the held-out test set it achieves:

- Accuracy: `0.992`
- Precision: `0.946`
- Recall: `0.814`
- F1: `0.875`

The project is strongest as a classification workflow rather than as a novelty claim. It shows a sensible response to class imbalance, a clear baseline-to-tuning progression, and a final interpretation layer through confusion matrix and feature importance. In the final feature ranking, `Torque (Nm)` is the most important variable.

## What this project demonstrates

- Class imbalance awareness in a tabular classification setting
- Comparison between multiple model families before final selection
- Reasonable tuning depth for tree-based and kernel-based models
- Post-fit interpretation instead of stopping at a single test score

## Project files

- `factory-machine-status-classification.ipynb` - main notebook
- `README.md` - project overview

## Related supporting material

A related presentation deck is available in `../docs/classification-and-regression-presentation.pdf` as supplementary context. The notebook is the primary artifact.
