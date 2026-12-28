# Week 2 Mini Project: Classification and Clustering

## Overview

In this project, I explored two basic Machine Learning tasks: classification and clustering. I used two datasets to understand how different algorithms work and how their results can be evaluated.

## Datasets and Approach

### Part A: Iris Classification

The Iris dataset contains measurements of 150 flowers from three species: Setosa, Versicolor and Virginica.

I used four features (sepal length, sepal width, petal length and petal width) to predict the flower species.

I trained and compared three models:
- K-Nearest Neighbors (KNN)
- Logistic Regression
- Decision Tree

I also used a Dummy Classifier as a baseline, 5-fold cross-validation to compare models, and a confusion matrix to examine incorrect predictions.

### Part B: Wine Clustering

For this part, I used the Wine dataset to group samples based on their chemical properties.

I scaled the features and applied K-Means clustering. To choose the number of clusters, I compared the Elbow Method and Silhouette Scores.

I selected **K = 3**, as it gave the highest silhouette score (approximately 0.285) among the tested values. I also used PCA to visualize the clusters in two dimensions.

## Key Learnings

- Learned how to inspect and prepare datasets before training models.
- Understood the difference between classification and clustering.
- Practised comparing models using cross-validation and evaluation metrics.
- Learned how feature scaling affects clustering.
- Used PCA to visualize high-dimensional data.

## Limitations and Improvements

The Iris dataset is relatively small, and the Wine clusters are not very clearly separated. In the future, I could try more algorithms, tune model parameters and experiment with different clustering techniques.

## Tools Used

Python, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn and Jupyter Notebook.

## How to Run

1. Install the required libraries:

   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter
   ```

2. Open the notebook:

   ```bash
   jupyter notebook week2_ml.ipynb
   ```

3. Run all cells in order.
