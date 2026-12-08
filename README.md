# DIIAI-17 --- Assignment 1.3: K-Means Clustering from Scratch

**Internship:** National Informatics Centre (NIC), Bhubaneswar\
**Assignment ID:** DIIAI-17\
**Assignment:** 1.3 --- K-Means Clustering from Scratch\
**Notebook:** `assignment-1-3` (Kaggle)

## Overview

This assignment implements the K-Means clustering algorithm from scratch
using NumPy. The task is to generate a synthetic 2D dataset containing
three distinct clusters, perform the K-Means assignment and
centroid-update steps for 10 iterations, and visualize the final
clusters and their centroids using Matplotlib.

The implementation uses NumPy broadcasting for the clustering
calculations. The K-Means implementation from `sklearn.cluster` must not
be used.

## Objectives

-   Generate 300 two-dimensional data points belonging to 3 clusters.
-   Understand the basic working of the K-Means clustering algorithm.
-   Assign each data point to its nearest centroid.
-   Recalculate centroids based on the assigned points.
-   Repeat the assignment and centroid-update process for 10 iterations.
-   Visualize the final clusters and converged centroid coordinates.

## Libraries and Technologies

  -----------------------------------------------------------------------
  Library / Tool                      Purpose
  ----------------------------------- -----------------------------------
  Python                              Implementation language

  NumPy                               Numerical operations, distance
                                      calculations, and broadcasting

  Matplotlib                          Scatter plot visualization

  `sklearn.datasets.make_blobs`       Generate the synthetic dataset only

  Kaggle Notebook                     Notebook execution environment
  -----------------------------------------------------------------------

**Important:** `sklearn.cluster.KMeans` is not used. The K-Means
algorithm is implemented using NumPy.

## Assignment Requirements

### 1. Dataset generation

Generate 300 samples with 3 distinct clusters in a two-dimensional
feature space using:

``` python
from sklearn.datasets import make_blobs

X, y = make_blobs(n_samples=300, centers=3)
```

Here, `X` contains the 2D data points. The generated labels `y` may be
used to understand or inspect the generated data, but the K-Means
implementation should perform its own cluster assignments.

### 2. K-Means implementation

Implement the following steps using NumPy:

1.  **Initialize centroids:** Select initial centroid coordinates from
    the dataset.
2.  **Calculate distances:** Calculate the distance from every data
    point to each centroid using NumPy operations and broadcasting.
3.  **Assign clusters:** Assign each point to the cluster whose centroid
    is nearest.
4.  **Update centroids:** Calculate the mean of the points assigned to
    each cluster.
5.  **Repeat:** Perform the assignment and centroid-update steps for 10
    iterations.

Do not use `sklearn.cluster.KMeans` for these steps.

### 3. Visualization

Use Matplotlib to create a scatter plot that displays:

-   Data points colored according to their final cluster assignments.
-   The final centroid coordinates using large `X` markers.
-   A clear distinction between the three clusters and their centroids.

## Workflow

``` text
Generate 300 two-dimensional data points
                  |
                  v
       Initialize 3 centroids
                  |
                  v
     Calculate point-to-centroid distances
                  |
                  v
       Assign points to nearest centroid
                  |
                  v
       Recalculate centroid coordinates
                  |
                  v
          Repeat for 10 iterations
                  |
                  v
       Plot final clusters and centroids
```

## How to Run

### Kaggle Notebook

1.  Open the Kaggle notebook for Assignment 1.3.
2.  Run the notebook cells in order.
3.  Check that the dataset is generated successfully.
4.  Verify that the K-Means assignment and centroid-update operations
    run for 10 iterations.
5.  View the final Matplotlib scatter plot.

The notebook can also be pulled using the Kaggle CLI:

``` bash
kaggle kernels pull deepika0713/assignment-1-3
```

### Local Environment (optional)

Install the required libraries:

``` bash
pip install numpy matplotlib scikit-learn
```

Run the Python script or notebook after installing the dependencies.
Scikit-learn is required only for `sklearn.datasets.make_blobs` to
generate the data; do not use its K-Means implementation.

## Expected Output

A Matplotlib scatter plot containing:

-   300 generated 2D data points.
-   Three final clusters represented using different colors.
-   Large `X` markers indicating the final centroid coordinates after 10
    iterations.

## Learning Outcomes

By completing this assignment, the intern gains practical understanding
of:

-   The working principle of K-Means clustering.
-   Distance-based cluster assignment.
-   Centroid calculation using the mean of assigned points.
-   NumPy broadcasting for numerical computations.
-   Visual interpretation of clustering results using Matplotlib.

------------------------------------------------------------------------

**Assignment status shown in the task brief:** Done\
**Note:** This README describes the requirements visible in the
assignment brief. The exact centroid initialization method and any
additional implementation details should be documented from the
submitted notebook if they differ from the suggested workflow above.
