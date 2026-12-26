# House Prices

A residential sale-price regression experiment using missing-value handling, feature transformations, one-hot encoding, a log-transformed target and Ridge Regression.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg) [![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/lucalullo/house-prices)

[Kaggle notebook](https://www.kaggle.com/code/lucalullo/house-prices) · [GitHub repository](https://github.com/lucalullo/house-prices) · [Original notebook](house-prices.ipynb)

[![Ridge regression on engineered housing features. Saved log-target holdout RMSE is 0.11728; the reported Kaggle score is 0.12676. Preprocessing precedes validation.](project-infographic.png)](project-infographic.png)

[View full-size infographic](project-infographic.png)

## Overview

The notebook uses the Kaggle House Prices competition to explore a transparent regression workflow. It imputes numerical medians and categorical missing values, removes selected area outliers, transforms skewed numerical columns and fits a fixed Ridge configuration.

## Methodology

- Inspect training and test data and fill categorical missing values with `None` and numerical missing values using training-table medians.
- Remove selected extreme-area observations; the saved training table contains 1,454 rows afterward.
- Transform the target with `log1p` and apply log transformations to selected skewed numerical columns (20 recorded).
- One-hot encode and align the competition feature columns, yielding 302 columns in the saved preview.
- Create an 80/20 holdout split, fit `Ridge(alpha=10)` and evaluate RMSE on the log target scale.
- Refit on the prepared labeled data, invert predictions with `expm1` and export `submission.csv`.

```text
Competition train / test
    → Full-table imputation + feature transforms
    → 80/20 split → Ridge (alpha=10)
    → Log-scale RMSE → refit → original-scale prices
```

## Observed results

| Measurement | Recorded / reported value | Provenance |
| --- | ---: | --- |
| Holdout RMSE | 0.11728 | Saved cell 19, log-transformed target |
| Kaggle competition score | 0.12676 | Author-reported historical competition score; not established by the archived notebook |
| Prepared training rows | 1,454 | Saved cell 7 |
| Aligned feature columns | 302 | Saved cells 15-17 |

The holdout RMSE comes from one split after preprocessing the labeled table. Because medians and skew-based transformations are selected before the split, this is not a fully fold-isolated preprocessing evaluation. The separately reported competition score should not be treated as the same measurement or as a verified leaderboard artifact.

Evidence: cells 4, 7, 9, 12-19 and 20-22.

## Getting started

### Requirements

Python 3, Jupyter, pandas, NumPy, SciPy, scikit-learn, Matplotlib and Seaborn.

For local study, install the main dependencies in a suitable Python environment:

```bash
python -m pip install jupyter pandas numpy scipy scikit-learn matplotlib seaborn
```

### Data and execution

Attach the [House Prices: Advanced Regression Techniques competition data](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data). The original train/test CSV paths are under `/kaggle/input/competitions/house-prices-advanced-regression-techniques/`. Competition files are not included.

For the hosted environment, open the Kaggle notebook linked above. For local study, start Jupyter in the project directory:

```bash
jupyter notebook
```

Open [house-prices.ipynb](house-prices.ipynb). If paths, dependencies or runtime settings need adjustment, use a separate working copy. Keep the archived export unchanged.

## Repository structure

```text
house-prices/
├── README.md
├── project-infographic.png
├── house-prices.ipynb
├── .gitignore
└── LICENSE
```

## Documentation

- [Project infographic](project-infographic.png) - visual overview, results and interpretation.
- [Original notebook](house-prices.ipynb) - archived implementation and saved outputs. Cell references in this README and infographic use one-based notebook positions, including Markdown cells. The Kaggle link may show a newer revision unless a specific version is linked.

## Limitations

- Numerical medians and skew-based feature choices are computed before validation. A fold-isolated pipeline would give a cleaner estimate.
- Selected outliers are removed before validation; the evaluation is on the retained rows, not every original training example.
- The model uses one fixed Ridge setting and one holdout split; no systematic search or cross-validation is shown.
- The competition score is dated project metadata, not independently established by the archived notebook.
- Generalization to other housing markets is not evaluated.

## Project status

Archived notebook experiment. The repository preserves the original Kaggle export, including its code, metadata and saved outputs. The documentation describes the archived run; it does not report a new experiment.

## Related projects

- [Used Car Prices](https://github.com/lucalullo/used-car-prices)
- [Building Decision Trees](https://github.com/lucalullo/building-decision-trees)

## License

This repository is licensed under the [MIT License](LICENSE). Third-party datasets and dependencies are subject to their respective terms.

## Author

Created by [Luca Lullo](https://github.com/lucalullo).

[Portfolio](https://www.lucalullo.dev/) · [Kaggle](https://www.kaggle.com/lucalullo) · [GitHub](https://github.com/lucalullo)
