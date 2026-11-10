
# Retail Loan Decisioning for an NBFC

Project: predict the loan amount to quote (regression) and whether a customer will default (classification), then turn the model into a cost-based approval policy.

## Files
- `NBFC_Capstone_Starter_Project.ipynb`: full analysis (cleaning, EDA, models, policy)
- `nbfc_loan_capstone_dataset.csv`: raw data (synthetic)
- `nbfc_loan_clean.csv`: cleaned data produced by the notebook
- `Decision_Memo.pdf`: one-page memo for the CRO

## How to run
1. `pip install -r requirements.txt`
2. Open the notebook in Jupyter and choose Kernel > Restart & Run All.

## Key results (test set)
- Loan amount: decision tree, R² 0.86
- Default: logistic regression, ROC-AUC 0.80
- Reject when predicted default probability is 18.6% or higher:
  profit Rs 5.75 crore vs Rs 4.71 crore for approving everyone

## Notes
Data is synthetic. Margin (8%) and loss (35%) are assumptions from the brief.