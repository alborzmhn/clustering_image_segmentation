# Image Segmentation with Clustering Methods

This repository contains a Jupyter Notebook for **semantic image segmentation** using clustering-based approaches.
It was developed as part of **Data Science (University of Tehran)** under the supervision of Dr. Bahrak, Dr. Yaghoobzadeh, and Dr. Doosti.

---

## Repository Structure

- `4-ImageSegmentation.ipynb` → Main notebook implementing segmentation pipeline.
- `config.json` → Config file specifying dataset paths and annotation locations.
- `task4_images/my_class/` → Processed dataset folder.
- `images/` → Source image dataset.
- `annotations/instances_default.json` → COCO-style annotation file.

---

## Workflow Overview

### 1. Dataset Preparation

- Sampled 50 images from source dataset.
- Resized images to **1/16** of original size for performance & memory efficiency.
- Maintained paired image–mask annotations.

### 2. Custom Dataset Class

- Implements `ClusteringDataset` for semantic segmentation.
- Loads image–mask pairs with optional transformations.
- Handles COCO-style annotation parsing.

### 3. Feature Extraction

- Used a pretrained **ResNet50** to extract high-dimensional features for each pixel/region.
- Features provide better representation than raw RGB values.

---

## Methods

### K-Means Clustering

- Partitions pixel features into *K* clusters.
- Used **Elbow Method** (inertia analysis) and **Silhouette Score** to select the optimal *K*.
- Produces segmentation masks by grouping similar pixel features.

### DBSCAN (Density-Based Spatial Clustering of Applications with Noise)

- Groups dense regions of pixel features without needing *K* in advance.
- Identifies irregularly shaped clusters and marks sparse regions as noise.
- Useful for detecting objects with non-uniform shapes.

### Evaluation

- **Silhouette Score**: Measures how well clusters are separated.
- **Elbow Method**: Detects optimal *K* for K-means.
- Visual comparison between original images and segmentation masks.

---

## Results

- **K-Means**: Effective for structured, well-separated objects; requires tuning of *K*.
- **DBSCAN**: Captures irregular shapes and noise; sensitive to parameter choices.
- Both methods provided useful segmentation insights, but with different strengths.

---

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```
