# Fraud Transparency — Alpha

\\ Prepared by Rudnyk Bohdan and Kiselova Anastasiia

> An alpha-stage prototype that explores online‑payment fraud patterns via an interactive Tableau dashboard.

## Quick links
- **Live dashboard:** https://public.tableau.com/app/profile/rudnyk.bohdan/viz/Book1_17604756940300/all?publish=yes
- **Demo video:** (in progress)
- **Dataset (Kaggle):** https://www.kaggle.com/datasets/marusagar/bank-transaction-fraud-detection
- **Analytical report (draft):** `report/analytical-report-draft.pdf`
- **Progress report:** `progress/progress-report.pdf`

## What’s in this alpha
- Interactive filters for **State**, **Bank Branch**, **Daytime** (Morning/Day/Evening/Night), **Merchant Category**, and **Transaction Type**  
- Visuals contain **Fraud rate by time**, **Category/Description tiles**, and **Map of fraud rate**
- Goal is to make fraud‑analysis patterns transparent and easy to communicate to stakeholders

## Data source

We explored a public dataset from India:  
Sagar Maru. Bank Transaction Fraud Detection - Kaggle dataset.  
Retrieved 13-10-2025 from https://www.kaggle.com/datasets/marusagar/bank-transaction-fraud-detection

## How to use
1. Open the Tableau link.
2. Use the filters (right panel) to slice by state/branch, time of day, and merchant category.

## Repository structure
```
/
├─ README.md                  
├─ assets/
│  └─ dashboard.png (just in case)
├─ tableau/
│  └─ LINK.md                       
├─ video/
│  └─ LINK.md                       
├─ report/
│  └─ analytical-report-draft.pdf
├─ progress/
│  └─ progress-report.pdf
├─ notebooks/
   └─ data_analysis.ipynb
```