# aml-transaction-analysis
# AML Transaction Analysis (IBM Synthetic Data)

Baseline models that rank transactions by money laundering risk.

**Dataset:** [IBM Transactions for Anti Money Laundering](https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml), HI-Small file

**Method:** time-based train/test split, Logistic Regression and Random Forest

**Result:** Random Forest PR-AUC 0.0392 (random ranking 0.0011); 26% precision in the top 100 alerts

**Limitations:** synthetic data, few features, no network analysis, not for real-world use
