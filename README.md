# Player Clustering for IOAI TST Kazakhstan — KMeans & PCA Pipeline

This repository contains a solution for the Player Clustering task from the second day of the IOAI TST (Team Selection Test) in Kazakhstan. The objective is to group football players into distinct clusters based on their technical skills and physical attributes.

## Table of Contents
- [Problem Description](#problem-description)
- [Solution Pipeline](#solution-pipeline)
- [Feature Engineering](#feature-engineering)
- [Preprocessing & Dimensionality Reduction](#preprocessing--dimensionality-reduction)
- [Clustering Model](#clustering-model)
- [Results](#results)
- [Usage](#usage)

---

## Problem Description
The task involves analyzing a dataset of football players with various skill ratings (e.g., passing, shooting, defending). The goal is to identify natural groupings (clusters) that represent different player roles or profiles. A key challenge is the high dimensionality of the data and the potential correlation between different skill sets.

## Solution Pipeline
This solution implements an automated pipeline for feature selection and clustering:
1. **Feature Engineering**: Generation of ratio-based features to capture relative strengths.
2. **Feature Selection**: Removal of low-variance and highly correlated features.
3. **Dimensionality Reduction**: Application of PCA to concentrate information.
4. **Clustering**: Grouping players using the K-Means algorithm.

## Feature Engineering
To better distinguish player roles, the pipeline generates **log-ratio features**:
* **Log-Ratios**: For all pairs of skill attributes, the model calculates $\log(a + \epsilon) - \log(b + \epsilon)$. This helps the model understand the relationship between skills (e.g., how much better a player is at shooting compared to defending) regardless of their absolute rating level.

## Preprocessing & Dimensionality Reduction
The data undergoes a multi-stage cleaning and transformation process:
* **Variance Thresholding**: Features with a variance lower than $1e-4$ are removed to eliminate uninformative data.
* **Correlation Filtering**: Redundant features with a correlation higher than $0.95$ are dropped to prevent bias in the distance metrics.
* **Scaling**: Data is normalized using `StandardScaler` to ensure all features contribute equally to the clustering.
* **PCA**: Principal Component Analysis is applied to retain **95% of the variance**, significantly reducing noise and dimensionality while preserving essential player characteristics.

## Clustering Model
The final clustering is performed using **K-Means**:
* **Optimal K**: Based on silhouette analysis and competition requirements, the model is configured for **6 clusters**.
* **Initialization**: The algorithm uses `n_init=30` and a fixed random state for reproducibility.

## Results
The pipeline successfully segmented the player base into 6 distinct groups. According to the evaluation metric for this task (B-Cubed F1 score), this approach provides a robust baseline for multi-positional clustering.

* **Number of Clusters**: 6
* **Target Metric (F1 Score)**: 0.62834

## Usage
1. **Data**: Ensure `train.csv` is placed in the input directory.
2. **Execution**: Run the `tst-day2-kmeans-correlations.ipynb` notebook.
3. **Output**: The script generates a `subm.csv` file containing the player IDs and their assigned cluster labels.

---
*Developed for the IOAI TST Kazakhstan Competition.*
