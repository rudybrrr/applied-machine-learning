# Applied Machine Learning

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Rudhresh_R-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rudhresh-r/)
[![GitHub](https://img.shields.io/badge/GitHub-rudybrrr-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rudybrrr)

This repository is a curated body of notebook-based machine learning work presented as one portfolio case study. It brings together four distinct problem types - classification, regression, customer segmentation, and time-series forecasting - under a single umbrella so the emphasis is on workflow quality, evaluation discipline, and technical range rather than on isolated notebook links.

## What this repo contains

The repo includes four projects:

| Project | Type | Summary | Main takeaway |
|---|---|---|---|
| `factory-machine-status-classification` | Binary classification | Predicts factory machine status from process and wear variables using tuned tree-based models and minority-class evaluation. | A solid classification workflow with class imbalance awareness and clear model comparison. |
| `house-price-regression` | Regression | Estimates house prices from mixed tabular housing features using a log target, engineered features, and pipeline-based preprocessing. | A clean regression workflow with interpretable features and modest but credible results. |
| `customer-segmentation` | Unsupervised learning | Compares KMeans, GMM, and Ward clustering to produce stable, interpretable customer segments from age, income, and spending data. | One of the strongest projects in the repo because the clustering choice is evidence-led and stability-tested. |
| `energy-consumption-forecasting` | Time-series forecasting | Forecasts monthly gas, electricity, and water consumption using chronological validation, ETS and SARIMAX comparison, residual checks, and forward forecasts. | The strongest project in the repo because the time-aware evaluation and final reporting are especially disciplined. |

## Repo structure

```text
.
|-- README.md
|-- applied-ml-audit.md
|-- applied-ml-case-study-content.md
|-- applied-ml-case-study-data.json
|-- applied-ml-github-plan.md
|-- docs/
|   |-- classification-and-regression-presentation.pdf
|   `-- segmentation-and-forecasting-presentation.pdf
|-- factory-machine-status-classification/
|   |-- README.md
|   `-- factory-machine-status-classification.ipynb
|-- house-price-regression/
|   |-- README.md
|   `-- house-price-regression.ipynb
|-- customer-segmentation/
|   |-- README.md
|   `-- customer-segmentation.ipynb
`-- energy-consumption-forecasting/
    |-- README.md
    `-- energy-consumption-forecasting.ipynb
```

## Featured projects

The two strongest portfolio-facing projects are:

- `energy-consumption-forecasting`: the clearest example of strong evaluation design, with a strict chronological split, baseline comparison, SARIMAX tuning, residual diagnostics, and forward forecasting.
- `customer-segmentation`: the strongest unsupervised-learning example, with multi-algorithm comparison, feature-set guardrails, repeated-seed stability checks, and interpretable cluster profiling.

The classification and regression projects remain useful because they widen the problem coverage and reinforce the consistency of the overall workflow.

## Methods and tools used across the repo

- Python and Jupyter Notebook
- pandas and NumPy for data handling
- Matplotlib and Seaborn for analysis and visualization
- scikit-learn for preprocessing, model comparison, tuning, and clustering
- statsmodels for time-series diagnostics and forecasting

Common patterns across the projects include explicit preprocessing, baseline-first evaluation, model comparison before final selection, and a final interpretation layer through feature importance, residual analysis, confusion matrices, or cluster profiling.

## Supporting materials

Two presentation decks are included under `docs/` as supplementary material:

- `docs/classification-and-regression-presentation.pdf`
- `docs/segmentation-and-forecasting-presentation.pdf`

These decks are supporting context only. The notebooks are the primary artifacts for methods, evaluation, and results.

## Notes on how to read this repo

This repository should be read as a curated ML portfolio, not as a random collection of notebooks and not as a production ML package. The strongest story is the consistency of the workflow across very different problem types: classification, regression, unsupervised segmentation, and forecasting.

Two notebook filenames still retain legacy internal naming in the current repo. The folder names and README titles use the public-facing project names instead.
