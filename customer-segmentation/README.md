# Customer Segmentation

One-line summary: Evidence-led clustering study comparing KMeans, GMM, and Ward clustering to produce stable, interpretable customer segments from standardized age, income, and spending data.

## Problem statement

This project segments customers into meaningful groups based on demographic and spending behavior. Because this is an unsupervised problem, the goal is not to maximize a single score in isolation, but to find a solution that is internally coherent, stable across runs, and interpretable enough to profile and act on.

## Dataset and task framing

The notebook works from a `200`-customer dataset with these fields:

- `CustomerID`
- `Gender`
- `Age`
- `Income (k$)`
- `How Much They Spend`

`CustomerID` is excluded from clustering inputs. The final segmentation is based on standardized numeric behavior variables rather than on arbitrary IDs or unsupported demographic additions.

## Workflow overview

- Inspect the dataset, missing values, duplicates, scale differences, and key bivariate relationships.
- Standardize the numeric clustering features.
- Create four feature-set variants:
  - baseline numeric features
  - numeric plus encoded gender
  - numeric plus engineered spend-to-income ratio
  - numeric plus both additions
- Compare KMeans, Gaussian Mixture Models, and Agglomerative Ward clustering across `k = 2..10`.
- Evaluate candidate solutions using silhouette, inertia, AIC/BIC, minimum cluster size, and repeated-seed stability with ARI for stochastic models.
- Reject engineered or gender-augmented feature sets when they do not improve the evidence.
- Fit the final solution, visualize it with PCA, profile the clusters, and define personas.

## Methods used

- StandardScaler
- KMeans
- Gaussian Mixture Models
- Agglomerative Ward clustering
- Silhouette analysis
- Inertia, AIC, and BIC
- Stability checks across multiple seeds
- Adjusted Rand Index
- PCA for visualization

## Evaluation approach

The notebook uses several layers of evidence rather than a single clustering score:

- silhouette for cluster cohesion and separation
- inertia for KMeans elbow analysis
- AIC and BIC for GMM comparison
- minimum cluster size to avoid impractical tiny segments
- repeated-seed stability with ARI for stochastic models

This is the right kind of evaluation discipline for an unsupervised learning project with no ground-truth labels.

## Final results and takeaways

The final selected solution is:

- Algorithm: `KMeans`
- Feature set: standardized `Age`, `Income`, and `Spending`
- `k = 6`

Key evidence for that choice:

- Silhouette: `0.4284`
- Stability mean: `0.4277`
- Stability std: `0.0008`
- ARI vs reference run: `0.9911`
- Minimum cluster size: `10.5%`

One of the most valuable parts of the notebook is what it rejects. The engineered `spend_to_income` feature and encoded gender were both tested, but they were not carried forward because they did not improve the final solution consistently enough. The final profiling step identifies an affluent low-spending cluster as the clearest conversion opportunity.

## What this project demonstrates

- Strong unsupervised-learning evaluation discipline
- Clear evidence for choosing both the algorithm and the final number of clusters
- Feature-set guardrails instead of adding variables by default
- Interpretability through PCA, profiling tables, personas, and segment-level recommendations

## Project files

- `customer-segmentation.ipynb` - main notebook
- `README.md` - project overview

## Related supporting material

A related presentation deck is available in `../docs/segmentation-and-forecasting-presentation.pdf` as supplementary context. The notebook is the primary artifact.
