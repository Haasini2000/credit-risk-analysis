# Credit Risk Analytics: Historical Loan Approvals

Reproducible analysis of historical loan approvals using decision trees and validation.

## Overview

Educational portfolio adaptation of a prior decision-tree exercise, independently refactored with AI assistance. The target is the historical approval decision, not default or repayment. No lending or eligibility decisions should be made from this study.

## Methodology

- Prepare a clearly defined historical approval label and selected financial features.
- Compare a dummy baseline and a decision tree tuned by stratified cross-validation.
- Evaluate once on a held-out test set; inspect confusion matrix and feature importances.
- Discuss historical-label bias and the difference between approval and default risk.

## Getting started

1. Clone or download this repository.
2. Install dependencies: `pip install pandas matplotlib 'scikit-learn>=1.2' jupyter`.
3. Place an authorized copy of `loan_data.csv` in the project directory. Expected columns: `Loan_Status`, `Credit_History`, `ApplicantIncome`, `CoapplicantIncome`, `LoanAmount`, `Loan_Amount_Term`.
4. Open [`loan_approval_analysis.ipynb`](./loan_approval_analysis.ipynb) in Jupyter or Google Colab and run the cells in order.

## Results

The notebook generates evaluation metrics and plots when run. Outputs are deliberately cleared in this portfolio copy; the updated pipeline has not been executed against the original data, so no performance figures are claimed here.

## Provenance and limitations

This is an AI-assisted portfolio adaptation of prior notebook work. Original Colab notebooks remain unchanged. No private data, datasets, or Drive paths are included. Verify data access and licensing before redistributing any dataset. See the notebook for analysis limitations.
