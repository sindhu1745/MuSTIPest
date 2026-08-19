# MuSTIPest

Implementation of **MuSTIPest: Multimodal Pest Prediction System for Integrated Pest Management in Agriculture 5.0**.

## Overview

MuSTIPest is a multimodal deep learning framework for agricultural pest prediction using heterogeneous environmental data. The framework integrates:

- Meteorological data
- Satellite-derived spectral indices
- Dynamic soil indices
- Static soil properties

Modality-specific representations are learned and subsequently integrated through a late-fusion architecture for pest-count prediction.

## Architecture

The MuSTIPest framework consists of:

- TCN + Multi-Head Self-Attention for weather data
- Dilated CNN + Multi-Head Self-Attention for spectral indices
- Dilated CNN + Multi-Head Self-Attention for dynamic soil indices
- MLP for static soil properties
- Late-fusion regression head

## Reproducibility

The experimental implementation is provided in:

`MuSTIPest_Reproducibility.ipynb`

The notebook contains the proposed model, ablation experiments, baseline comparisons, evaluation metrics, and prediction visualizations.

## Requirements

The implementation uses:

- Python
- PyTorch
- NumPy
- Pandas
- scikit-learn
- Matplotlib

## Dataset

The implementation expects the processed multimodal dataset at:

`data/final_multimodal_fusion_dataset.csv`

Dataset availability and preparation details are described in the corresponding paper.

## Citation

If you use this implementation, please cite the corresponding MuSTIPest publication.

## Code Availability

This repository provides the implementation and experimental code associated with the MuSTIPest study.
