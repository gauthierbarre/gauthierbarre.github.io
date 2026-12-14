---
title: "Click-through-rate prediction on Avazu: features before models"
summary: From a logistic regression on a few one-hot columns to boosted trees, hashed random forests and a blend, on one million ad impressions.
topic: Machine learning
date: 2026-12-14
notebook: ctr_avazu.ipynb
---

Predicting whether an online ad will be clicked, on a sample of 1,000,000 impressions from the
[Avazu CTR dataset](https://www.kaggle.com/c/avazu-ctr-prediction/data) (11 days of logs, 17% clicks).
Almost every column is categorical, some with hundreds of thousands of values, so the main question is
how to encode them.

**What the notebook does**

- Explores the click rate by hour, day, ad size and site category, and builds a `user` identifier for
  devices without a proper id.
- Fits a logistic regression on 12 low-cardinality columns, then on every column one-hot encoded, keeping
  only values seen more than 100 times (1,971 of 713,334).
- Tries gradient boosting and XGBoost, and uses the leaves of the boosted trees as extra features for the
  logistic regression.
- Merges rare values, hashes the columns, and trains random forests and XGBoost on them.
- Blends five models with a logistic regression fitted on a held-out part of the training set.

**What it shows**

Accuracy is useless here: predicting "no click" everywhere already gives 83%. Measured by ROC AUC on a
10% test set, most of the gain comes from the features: the same logistic regression goes from 0.676 to
0.738 when every column is used. After that, every model lands between 0.725 and 0.742. The best are the
logistic regression with tree leaves (AUC 0.7415, lowest log loss 0.4001), the random forest on hashed
features (0.7413) and the blend (0.7417), within a few thousandths of each other. More trees barely help.
