# ROC-AUC Analysis

This repository contains a Jupyter notebook for learning and experimenting with Receiver Operating Characteristic (ROC) curves and Area Under the Curve (AUC) metrics for classification models.

## Contents

- `roc_auc_notebook.ipynb` — A Jupyter notebook demonstrating:
  - binary classification with logistic regression
  - ROC curve generation and AUC calculation
  - confusion matrix and threshold evaluation
  - ROC comparison across multiple models
  - multi-class ROC using one-vs-rest
- `roc_comparison.png` — Saved ROC comparison plot from the notebook

## Getting Started

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Launch the notebook:

```bash
jupyter notebook roc_auc_notebook.ipynb
```

3. Run cells sequentially and explore model performance and ROC/AUC metrics.

## Notes

- The notebook uses `scikit-learn` for model training and metrics.
- It also includes `xgboost` for model comparison.
- If you do not want to install `xgboost`, you can comment out or remove that section in the notebook.
