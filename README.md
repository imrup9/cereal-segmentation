# Cereal Segmentation Analysis

This project performs unsupervised learning to segment breakfast cereals based on their nutritional content. 

## Dataset
The project utilizes a cereal dataset (`cereal.csv`) containing nutritional information for various popular breakfast cereals. 

Key features include:
- Manufacturer
- Calories
- Protein (g)
- Fat
- Sugars
- Vitamins and Minerals

## Methodologies
We compare three distinct clustering approaches to identify natural groupings of cereals:

1. **K-Means Clustering**: Partitioning cereals into K clusters based on Euclidean distance.
2. **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**: Identifying clusters based on density and handling noise/outliers effectively.
3. **Hierarchical Clustering**: Building a tree-like hierarchy of clusters to understand the nested relationships between cereal nutritional profiles.

## Project Structure
- `cereal.csv`: Source dataset.
- `kmeans_clustering.ipynb`: Analysis using K-Means.
- `dbscan_clustering.ipynb`: Analysis using DBSCAN.
- `hierarchical_clustering.ipynb`: Analysis using Hierarchical Clustering.

---
*Generated with Claude Code*
Co-Authored-By: Claude Code <noreply@anthropic.com>
