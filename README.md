# Image Classification, Segmentation & PCA

A deep learning project covering multi-label image classification, semantic segmentation, and a from-scratch PCA implementation for image compression — built as part of a Machine Learning for Data Science course assignment.

> **Coursework note:** This project was done as **Assignment 2** for the course **DS 216: Machine Learning for Data Science**, taught by **Prof. Vaanathi Sundaresan**, at the **Indian Institute of Science (IISc), Bengaluru**.

## Overview

This project has three main parts:

1. **Multi-Label Image Classification** — Identifies multiple objects present in a single image.
2. **Semantic Segmentation** — Labels every pixel in an image to outline object shapes and boundaries.
3. **PCA (Principal Component Analysis)** — A from-scratch implementation used to compress images while preserving key visual information.

## What's Inside

### 1. Multi-Label Classification
- Uses a pre-trained ResNet50 model, fine-tuned on a custom dataset.
- Trained to predict multiple object categories per image (not just one).
- Loss function: Binary Cross-Entropy with Logits.

### 2. Semantic Segmentation
- Uses a ResNet101-based encoder with an ASPP (Atrous Spatial Pyramid Pooling) module and a U-Net style decoder.
- Improves boundary precision and handles objects at different scales.
- Trained with data augmentation (flipping, rotation, color jittering) and evaluated with test-time augmentation.

### 3. PCA Implementation
- Implemented from scratch in NumPy (no external PCA library used).
- Reduces high-dimensional image data (4096 dimensions per image) into a smaller number of components.
- Includes reconstruction error analysis to show how image quality changes as more components are used.

## Model Evaluation

To confirm that the segmentation improvements were real (and not due to random chance), the project includes:
- **Wilcoxon Signed-Rank Test** — a statistical test comparing per-image performance between the baseline and improved model.
- **Bootstrap Resampling** — used to estimate a confidence interval for the model's performance, showing how stable the results are.

## Tech Stack

- Python
- PyTorch / Torchvision
- NumPy
- Scikit-learn
- Matplotlib

## Results Summary

| Task                      | Result |
|---------------------------|--------|
| Image Compression (PCA)   | Reconstructed images with high fidelity using a fraction of the original data size |
| Semantic Segmentation     | Improved performance over baseline model, confirmed with statistical testing |

## Author

**Satyajeet Kumar**  
DS 216: Machine Learning for Data Science (Prof. Vaanathi Sundaresan), IISc Bengaluru — Assignment 2
