# Breast Cancer Detection using Deep Learning

## Overview

This project performs breast cancer classification using mammogram images from the CBIS-DDSM dataset.

Models used:
- ResNet50
- EfficientNetB0
- DenseNet121 + Transformer
- DenseNet121 + SVM
- DenseNet121 + XGBoost

## Features

- ROI Extraction
- CLAHE Enhancement
- CNN Feature Extraction
- Hybrid Deep Learning Models
- ROC Curve Analysis
- t-SNE Visualization

## Dataset

CBIS-DDSM Dataset:
https://www.cancerimagingarchive.net/

## Installation

```bash
pip install -r requirements.txt
```

## Run

```bash
jupyter notebook
```

## Results

The project compares multiple deep learning architectures using:
- AUC
- Sensitivity
- F1 Score