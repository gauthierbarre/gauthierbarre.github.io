---
title: "Binary classification: from the Bayes classifier to logistic regression"
summary: Bayes classifier, LDA, logistic regression with polynomial features, ROC curves, and a logistic regression written from scratch.
topic: Machine learning
date: 2026-12-14
notebook: linear_classifiers.ipynb
---

A path through binary classifiers on synthetic data, where the optimal answer is known. For two Gaussian
classes with a shared covariance, the Bayes classifier is linear and has a closed form; linear
discriminant analysis (LDA) estimates it from samples, and logistic regression models the class
probability directly.

**What the notebook does**

- Draws the Bayes boundary of a Gaussian mixture for balanced and unbalanced, correlated classes.
- Implements LDA and compares its estimated boundary with the Bayes boundary (90% test accuracy).
- Moves to the two-moons dataset, where the Gaussian assumption fails, and compares LDA, logistic
  regression and logistic regression with polynomial features of degree 3 and 7.
- Compares the models with ROC curves and AUC.
- Writes logistic regression from scratch with gradient descent on the cross-entropy.

**What it shows**

On the two moons, LDA and plain logistic regression reach nearly the same AUC (0.922 and 0.923): both draw
a straight line. Degree-3 polynomial features raise the AUC to 0.982. Without regularisation, degree 7
gives a more wiggly boundary, and its higher test accuracy (95.3% against 93%) is not a guarantee that it
generalises. The hand-written gradient descent reaches the same test accuracy as scikit-learn (82.3%).
