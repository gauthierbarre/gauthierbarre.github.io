---
title: "k-nearest neighbours from scratch: cost and choice of k"
summary: A kNN classifier written in NumPy, its inference cost, and how k moves the model from overfitting to underfitting.
topic: Machine learning
date: 2026-12-14
notebook: knn_from_scratch.ipynb
---

A k-nearest-neighbours classifier written in NumPy, with the same `fit` / `predict` interface as
scikit-learn, on the [Breast Cancer Wisconsin dataset](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)
(569 tumours, 30 features, two classes). Features are standardised, since kNN relies on Euclidean
distance and would otherwise be dominated by the features with the largest scales.

**What the notebook does**

- Implements the classifier: vectorised distances to every training point, the k closest, majority vote.
- Times fit and prediction on stratified subsets of 50 to 400 training points.
- Tracks train and test accuracy for k from 1 to 21.
- Draws the decision boundary on two features for k = 1, 10 and 21.

**What it shows**

Fitting costs nothing, while prediction time grows linearly with the training set: kNN moves all the cost
to inference. At k = 1 train accuracy is 100% and test accuracy about 95%; test accuracy peaks around
k = 9–11. The 2D boundaries make the bias–variance trade-off visible: jagged islands at k = 1, a smooth
boundary at k = 10, an almost linear one at k = 21.
