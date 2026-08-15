# Credit Card Fraud Risk Screening

A machine learning project focused on detecting rare fraudulent credit card transactions while controlling unnecessary false alarms.

## Project Overview

Credit card fraud detection is a highly imbalanced classification problem.

In this dataset:

* Total transactions: 284,807
* Genuine transactions: 284,315
* Fraudulent transactions: 492
* Fraud rate: 0.1727%
* Imbalance ratio: approximately 578 genuine transactions for every fraud transaction

Because fraud is extremely rare, overall accuracy alone can be misleading.

This project therefore focuses on:

* Precision
* Recall
* F1-score
* ROC-AUC
* False positives
* False negatives
* Fraud detection rate
* Probability threshold analysis

## Methodology

The workflow follows:

1. Data inspection and class-imbalance analysis
2. Stratified train-test split
3. Training-only feature scaling
4. Baseline Logistic Regression
5. SMOTE applied only to training data
6. Logistic Regression trained on balanced data
7. Baseline vs SMOTE error comparison
8. Probability threshold analysis
9. Selection of a practical fraud-screening operating point

## Why Accuracy Is Not Enough

The baseline Logistic Regression model achieved 99.92% accuracy.

However, it detected only 63 of the 98 fraudulent transactions in the test set and missed 35 fraud cases.

This demonstrates why fraud detection should not be judged using accuracy alone.

## Baseline Model

Baseline Logistic Regression results:

* Precision: 82.89%
* Recall: 64.29%
* F1-score: 72.41%
* ROC-AUC: 95.52%
* Fraud detected: 63 / 98
* Fraud missed: 35
* False alarms: 13

## SMOTE Experiment

SMOTE was applied only to the training data to avoid data leakage.

Using the default 0.50 threshold:

* Fraud detected: 90 / 98
* Fraud missed: 8
* False alarms: 1,522
* Recall: 91.84%

SMOTE substantially improved fraud detection, but also generated many more false alarms.

## Threshold Analysis

Different classification thresholds were tested to find a better balance between detecting fraud and controlling false alerts.

At the selected threshold of 0.99:

* Precision: 55.84%
* Recall: 87.76%
* F1-score: 68.25%
* Fraud detected: 86 / 98
* Fraud missed: 12
* False alarms: 68

This retained most of the fraud-detection improvement while reducing false alarms dramatically compared with the default SMOTE threshold.

## Final Comparison

| Approach                   | Fraud Detected | Fraud Missed | False Alarms |
| -------------------------- | -------------: | -----------: | -----------: |
| Baseline                   |             63 |           35 |           13 |
| SMOTE - Default Threshold  |             90 |            8 |         1522 |
| SMOTE - Selected Threshold |             86 |           12 |           68 |

## Key Learning

The project highlights that fraud screening is not simply about maximizing accuracy.

A useful fraud-detection system must balance:

* catching fraudulent transactions
* minimizing missed fraud
* controlling false alarms

The selected threshold of 0.99 is a practical operating point among the thresholds tested in this project and is not claimed to be universally optimal.

## Project Structure

```text
Credit-Card-Fraud-Risk-Screening/
│
├── data/
│   └── creditcard.csv
│
├── notebooks/
│   └── credit_card_fraud_risk_screening.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

The dataset is excluded from GitHub due to its size.

## Technologies Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Imbalanced-learn, Logistic Regression, and SMOTE.

## Author

Yogesh Kumar
