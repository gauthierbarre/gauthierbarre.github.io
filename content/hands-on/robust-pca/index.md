---
title: "PCA under heavy tails: what outliers do, and a robust fix"
summary: PCA recovers a known 3D structure in 5D data, breaks with 10% of Cauchy outliers, and recovers with a Minimum Covariance Determinant estimate.
topic: Statistics
date: 2026-12-14
notebook: robust_pca.ipynb
---

Principal component analysis on simulated data whose structure is known: 1,000 points of a Student-t
distribution in three dimensions, embedded in five dimensions, shifted and blurred with small Gaussian
noise. Then 10% of the points are replaced by Cauchy outliers.

**What the notebook does**

- Simulates multivariate Student-t samples, $X = \mu + \sqrt{\nu / W_\nu}\, Z$, down to the Cauchy case.
- Builds the low-rank data and checks its rank with the singular values.
- Runs PCA, and checks that it matches the eigendecomposition of the covariance matrix.
- Contaminates the data and compares naive PCA with PCA on a Minimum Covariance Determinant (MCD)
  estimate of the covariance.

**What it shows**

On clean data, the first three components explain 99.8% of the variance, and the last two have the
variance of the added noise (about 0.025). With 10% of outliers, naive PCA loses the structure: the
cosine between the first component and the original one falls to 0.18. With the MCD covariance, every
component is back within a cosine of 0.99 of the original, and the estimated centre is close to the clean
mean. The MCD eigenvalues are smaller than the true ones, because keeping the most central 75% of the
points also trims the genuine tails of the signal.
