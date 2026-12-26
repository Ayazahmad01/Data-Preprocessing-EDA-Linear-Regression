<div align="center">
  <img src="docs/project-cover.svg" alt="Data Preprocessing &amp; EDA project cover" width="100%">
</div>

# Data Preprocessing & Exploratory Data Analysis

**Data science coursework | Loan-default classification notebook**

This repository retains its original name, `Data-Preprocessing-EDA-Linear-Regression`. The currently checked-in notebook actually covers supervised classification, including data preprocessing and exploratory analysis. It does not contain a linear regression implementation.

## Implemented workflow

| Stage | Techniques in the notebook |
| --- | --- |
| Data loading | Read the loan-default workbook |
| Exploration | Dataset summary, class distribution and correlation heatmap |
| Data preparation | Missing-value handling, categorical encoding and stratified 80/20 split |
| Feature scaling | StandardScaler fitted on training features |
| Model comparison | KNN, Logistic Regression, Decision Tree, SVM and Random Forest |
| Evaluation | Accuracy, precision, recall, F1-score and confusion matrices |

```mermaid
flowchart LR
    A[Workbook] --> B[EDA]
    B --> C[Preprocess]
    C --> D[Train/test split]
    D --> E[Scale and classify]
    E --> F[Compare metrics]
```

## Files

- [Assignment_09.ipynb](Assignment_09.ipynb) — notebook with saved outputs and model comparison.
- `5_Loan_Default.xlsx` — input workbook; the notebook reads the Loan Default sheet.

## Local setup

Run these commands in the repository directory using Python 3:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scikit-learn openpyxl
jupyter notebook Assignment_09.ipynb
```

Keep the Excel file beside the notebook and run cells in order. The notebook uses `random_state=42` for the split.

## Scope and related work

The current notebook is also present in [Supervised-Classification](https://github.com/Ayazahmad01/Supervised-Classification). This repository is retained as a coursework record; it should not be considered evidence of a separate regression implementation. Regression metrics such as MAE, MSE, RMSE and R² are outside the checked-in notebook's current scope.

The notebook performs some preprocessing before the split. In a more rigorous evaluation, all learned preprocessing should be fitted on training data only. This is educational work, not a validated credit-decision system.

The source was reviewed for this documentation update; the notebook was not rerun, and no new results are claimed.

## Author

[Ayaz Ahmad](https://github.com/Ayazahmad01)
