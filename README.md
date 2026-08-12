# Iris Dataset Clustering Analysis

## Project Overview

This project applies unsupervised machine learning techniques to the Iris dataset to identify natural groupings within the data.

The following clustering algorithms are implemented:

- KMeans Clustering
- Hierarchical Clustering

The Iris dataset is loaded from the `sklearn` library. The species/target labels are excluded from the clustering process because clustering is an unsupervised learning technique.

## Dataset

The Iris dataset contains 150 observations and four numerical features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

The dataset is available through the `sklearn.datasets` library.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- Matplotlib
- Scikit-learn
- SciPy

## Project Steps

### 1. Loading and Preprocessing

The Iris dataset is loaded using `sklearn.datasets.load_iris()`.

The species/target information is excluded from the dataset before applying the clustering algorithms.

### 2. KMeans Clustering

KMeans clustering is applied with three clusters.

The clusters are visualized using petal length and petal width. The cluster centroids are also displayed in the visualization.

### 3. Hierarchical Clustering

Agglomerative Hierarchical Clustering is applied with three clusters using Ward linkage.

The resulting clusters are visualized using petal length and petal width.

A dendrogram is also generated to visualize the hierarchical grouping of the observations.

## Results

Both KMeans and Hierarchical Clustering were able to identify meaningful groups within the Iris dataset based on the numerical features.

The clustering results demonstrate how unsupervised learning algorithms can discover patterns and group similar observations without using predefined species labels.

## Files

| File | Description |
|---|---|
| `Iris_Clustering_Analysis.ipynb` | Jupyter Notebook containing data preprocessing, clustering implementation, visualizations, and explanations |
| `README.md` | Project documentation |

## How to Run

1. Clone or download this repository.
2. Open `Iris_Clustering_Analysis.ipynb` using Jupyter Notebook or JupyterLab.
3. Install the required Python libraries if necessary.
4. Run the notebook cells sequentially.

## Author

Neethu Mohan
