# Money Laundering Detection (IBM AML Dataset)

Detecting suspicious transactions using machine learning (XGBoost) and graph analysis.

## Overview
Money laundering is rare and hard to detect: in this dataset only about 0.1% of transactions are laundering. This project builds a classifier on a time-based split, handles the class imbalance, tunes the decision threshold, and explores laundering networks with graph analysis.

## Dataset
- IBM Transactions for Anti-Money Laundering (HI-Small), a synthetic dataset
- 5,078,345 transactions, 5,177 of them labeled as laundering (about 0.1%)
- Download: https://huggingface.co/datasets/bbfizp/AMLSim-HI-Small
- Place HI-Small_Trans.csv in the project folder (the file is not included in this repository because of its size)

## Approach
1. Data cleaning and quality checks
2. Exploratory analysis: payment format, amounts, time patterns
3. Feature engineering at three levels: transaction, time, and account behavior
4. Time-based train/test split (80% / 20%)
5. XGBoost with class weighting for the imbalance
6. Evaluation with PR-AUC, precision and recall (accuracy is misleading here)
7. Decision threshold tuning
8. Model interpretation with XGBoost feature importance and SHAP values
9. Graph analysis of laundering transactions with NetworkX

## Results
- PR-AUC: 0.39 (random baseline: 0.0018)
- Default threshold (0.5): recall 0.86, precision 0.035
- Tuned threshold (0.975): precision 0.365, recall 0.427, F1 0.394
- False alarms reduced by 97% after threshold tuning (43,054 to 1,333)

!Precision-Recall curve

## Key findings
- Most important features: payment format, then sender activity (transaction count, unique receivers) and amount.
- Graph analysis: the laundering transactions form 1,843 separate groups, mostly small, plus a few large hub-and-spoke networks. Two accounts sent money to 236 and 156 different accounts.

!Laundering network

## Limitations
- The dataset is synthetic, so real-world performance may differ.
- Account-level statistics were computed on the full dataset, which may leak some future information into the features.
- The graph analysis uses labels, so it is used for exploration only, not as a model input.
- The decision threshold was tuned on the test set, so the reported precision and recall may be slightly optimistic.

## How to run
pip install -r requirements.txt
Open aml.ipynb and run all cells.

## Tools
Python, pandas, scikit-learn, XGBoost, NetworkX, SHAP, matplotlib, seaborn

## Visualizations

### 1. Network Graph
!Network Graph

### 2. Precision-Recall Curve
!Precision-Recall Curve

### 3. Class Imbalance
!Class Imbalance

### 4. SHAP Feature Importance
!SHAP Feature Importance

