# Cereal Segmentation Analysis 🥣

An unsupervised machine learning project to segment breakfast cereals based on their nutritional profiles using multiple clustering algorithms.

## 📊 Dataset Overview
The project uses the `cereal.csv` dataset, which contains nutritional information for 74 popular breakfast cereals. 

### Nutritional Summary Statistics
| Feature | Mean | Std Dev | Min | Max |
| :--- | :--- | :--- | :--- | :--- |
| **Calories** | 105.5 | 18.4 | 50.0 | 160.0 |
| **Protein (g)** | 2.5 | 1.1 | 1.0 | 6.0 |
| **Fat** | 0.95 | 0.96 | 0.0 | 5.0 |
| **Sugars** | 6.77 | 4.47 | -1.0 | 15.0 |
| **Vitamins** | 28.38 | 22.79 | 0.0 | 100.0 |

### Top Manufacturers
- **Kelloggs**: 23 items
- **General Mills**: 22 items
- **Quaker Oats**: 8 items
- **Post**: 8 items
- **Nabisco**: 6 items

## 🚀 Clustering Methodologies

### 1. K-Means Clustering
Segments cereals into K distinct groups by minimizing within-cluster variance.
- **Optimal K Search**: Evaluated using the **Elbow Method**.
- **Visualization**: Clusters are projected onto a 2D plane using **Principal Component Analysis (PCA)**.
- **Findings**: Successfully separates "Healthy/High-Fiber" cereals from "Sugary/Kids" cereals.

### 2. DBSCAN (Density-Based Spatial Clustering)
Identifies clusters based on the density of data points.
- **Handling Noise**: Effectively identifies outliers (cereals with unique nutritional profiles like *Mueslix Crispy Blend*).
- **Parameters**: Optimized using k-distance plots to find the ideal epsilon.

### 3. Hierarchical Clustering
Builds a nested hierarchy of clusters.
- **Dendrogram**: Provides a tree-like visualization of cereal similarities.
- **Linkage**: Uses **Ward's Method** to minimize the variance within clusters.

## 📈 Key Insights
- **The "Sugary" Cluster**: High in sugar and calories, typically associated with children's cereals.
- **The "Nutritious" Cluster**: High in protein and fiber, lower in sugar.
- **The "Fortified" Cluster**: Cereals with exceptionally high vitamin and mineral content (100% DV).

## 🛠️ Project Structure
- `cereal.csv`: The source nutritional data.
- `kmeans_clustering.ipynb`: K-Means implementation and Elbow analysis.
- `dbscan_clustering.ipynb`: Density-based clustering and outlier detection.
- `hierarchical_clustering.ipynb`: Dendrogram visualization and agglomerative clustering.

---
*Generated with Claude Code*
Co-Authored-By: Claude Code <noreply@anthropic.com>
