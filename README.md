# Iris-Flower-Data-Analysis-using-KMean-Clustering 1
# Iris Flower Data Analysis using KMeans Clustering

## Project Overview
This project applies **unsupervised machine learning** techniques to analyze patterns in the famous Iris flower dataset.  
The main goal is to group similar flowers into clusters without using the target labels.

The project includes:
- Data preprocessing
- Feature scaling
- KMeans Clustering
- Hierarchical Clustering
- Data visualization with scatter plots and dendrograms

---

## Objective
The objective of this project is to apply clustering algorithms to identify natural groupings in the Iris dataset.

Algorithms used:
- **KMeans Clustering**
- **Hierarchical Clustering (Agglomerative Clustering)**

---

## Dataset
Dataset used: **Iris Dataset** from Scikit-learn

Features:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target labels were removed to perform unsupervised learning.

---

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- SciPy

---

## Project Workflow

### 1. Import Libraries
Imported required libraries for:
- Data handling
- Visualization
- Clustering

### 2. Load Dataset
Loaded Iris dataset using:

```python
from sklearn.datasets import load_iris
```

### 3. Data Preprocessing
- Converted dataset into DataFrame
- Removed target labels
- Standardized features using `StandardScaler`

### 4. KMeans Clustering
Applied KMeans with:
- Number of clusters = 3

Generated:
- Cluster labels
- Scatter plot visualization

### 5. Hierarchical Clustering
Applied Agglomerative Clustering with:
- Number of clusters = 3

Generated:
- Cluster labels
- Dendrogram
- Scatter plot visualization

---

## Results

### KMeans Clustering
- Successfully grouped data into 3 clusters
- One cluster is clearly separated, showing strong feature distinction

### Hierarchical Clustering
- Dendrogram confirms presence of 3 main clusters
- Similar grouping observed compared to KMeans

---

## Key Insights
- Iris dataset naturally forms 3 clusters
- Petal measurements are strong indicators for clustering
- Both clustering methods produced meaningful groupings

---

## Conclusion
In this project, clustering techniques were successfully applied to the Iris dataset without using labeled outputs.

Both:
- **KMeans Clustering**
- **Hierarchical Clustering**

were able to identify natural patterns and group the flowers effectively.

This project demonstrates how unsupervised learning can discover hidden structures in data.
