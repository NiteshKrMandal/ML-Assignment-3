# M26CSA005 — Machine Learning Assignment 3

**Student:** Nitesh Kumar Mandal
**Roll Number:** M26CSA005
**Repository:** https://github.com/NiteshKrMandal/ML-Assignment-3
**Random Seed:** 26005

## Overview

This repository contains the notebook, experiment artifacts, checkpoints,
logs, evaluation results, and visualizations for the CIFAR-10 ML Assignment 3.

### Assignment sections
- Q1: MLP comparison and memorisation experiment.
- Q2: CNN versus MLP, spatial permutation, translation and confidence analysis.
- Q3: Convolutional autoencoders, denoising and frozen representations.
- Q4: SVM kernels, difficult class pairs and K-Means clustering.

## Repository Structure

```text
M26CSA005-ML-Assignment-3/
├── README.md
├── requirements.txt
├── ENVIRONMENT.txt
├── notebooks/
│   └── ml-assignment-3.ipynb
├── data/splits/
│   └── cifar10_split.npz
├── experiments/
│   ├── q1_mlp/
│   ├── q2_cnn_vs_mlp/
│   ├── q3_autoencoders/
│   ├── q3_denoising/
│   ├── q3_representations/
│   ├── q3_summary/
│   └── q4_svm_clustering/
├── outputs/
└── external_artifacts/
```

The academic report is submitted separately as a PDF.

## Dataset and Split

Dataset: CIFAR-10.

- Training samples: 45,000
- Validation samples: 5,000
- Official test samples: 10,000
- Random seed: 26005

The saved stratified split is provided in `data/splits/cifar10_split.npz`.
The CIFAR-10 dataset itself is not included; obtain it through the
official CIFAR-10 source or the torchvision dataset interface.

## Environment

| Component | Version |
|---|---|
| Python | 3.13.16 |
| PyTorch | 2.11.0+cu130 |
| Torchvision | 0.26.0+cu130 |
| CUDA | 13.0 |
| GPU | NVIDIA Tesla T4 |
| NumPy | 2.1.3 |
| Pandas | 2.3.3 |
| Matplotlib | 3.10.0 |
| Scikit-learn | 1.6.1 |
| SciPy | 1.16.3 |

See `ENVIRONMENT.txt` and `requirements.txt` for dependency details.

## Installation

Install a compatible PyTorch and Torchvision build using:
https://pytorch.org/get-started/locally/

Install the remaining dependencies:

```bash
pip install -r requirements.txt
```

For closest reproduction, use Kaggle Notebooks with GPU acceleration.

## Exact Reproduction Instructions

The complete experiment workflow is in:
`notebooks/ml-assignment-3.ipynb`.

1. Open the notebook in Kaggle or Jupyter.
2. Make the CIFAR-10 dataset available.
3. Enable GPU acceleration when available.
4. Install the dependencies.
5. Execute notebook cells sequentially from beginning through Q4.
6. Inspect the generated logs, checkpoints, metrics and figures.

Local Jupyter command:

```bash
jupyter notebook notebooks/ml-assignment-3.ipynb
```

There are no separate train.py or evaluate.py command-line entry points.
The notebook is the authoritative experiment workflow.

## Experiment Artifacts

The experiment folders contain model checkpoints, training histories,
evaluation metrics, CSV result tables and visualizations.

The Q3 summary folder contains consolidated tables, figures and
interpretation notes. It is not the separately submitted PDF report.

## Large and Regenerable Files

The CIFAR-10 dataset is excluded from the repository.
Cached Q3 feature arrays are excluded because they can be regenerated
from the encoder checkpoints and notebook workflow.

Some large checkpoints are handled separately because of GitHub file-size
limits.  
File: denoising_ae_best.pth
Download: [denoising_ae_best.pth](https://github.com/NiteshKrMandal/ML-Assignment-3/releases/download/v1.0/denoising_ae_best.pth)
After downloading, place the checkpoint in:

experiments/q3_denoising/checkpoints/denoising_ae_best.pth

The notebook uses this checkpoint for the Q3b denoising autoencoder evaluation and Q3c representation experiments.

## Reproducibility Notes

- Random seed: 26005, derived from roll number M26CSA005.
- Validation data is used for model selection.
- The official test set is reserved for final evaluation.
- Q2 transformations and Q4 subset selection use saved experiment artifacts.
- Q4 clustering uses the fixed 10,000-sample training subset.
- Results may vary across hardware and library versions.

## Academic Use

Prepared for Machine Learning Assignment 3.
