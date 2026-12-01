[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Babakmamnoon/multimodal-transformer-dti-davis/blob/main/multimodal_transformer_dti_davis.ipynb)

# Drug-Target Interaction Prediction with Multimodal Transformers

**Task:** Predict binding affinity ($\text{p}K_d$) and active/inactive interaction status between small-molecule ligands and protein kinase targets using a dual-branch transformer with cross-attention fusion.

**Dataset:** DAVIS Kinase Inhibitor Dataset (via Therapeutic Data Commons / `PyTDC`) — 68 drugs $\times$ 442 kinases (~30,000 measured $K_d$ values).

**Architecture:** Drug SMILES encoder + Protein sequence encoder $\rightarrow$ Cross-Attention Fusion $\rightarrow$ $\text{p}K_d$ regression + binary classification heads.

---

## Overview

In silico Drug-Target Interaction (DTI) prediction prioritizes compound-target pairs for biochemical screening and polypharmacology profiling prior to wet-lab assays. This notebook provides an end-to-end workflow covering data acquisition, from-scratch transformer components, multi-task training, industrial evaluation metrics, probability calibration, explainability (XAI), uncertainty quantification, statistical validation, and pre-trained representation probing.

### Key Components
- **From-Scratch Transformer Blocks:** Scaled dot-product attention, multi-head attention, sinusoidal positional encoding, feed-forward networks, and residual connections.
- **Cross-Attention Fusion:** Bidirectional/cross-modal attention coupling ligand and kinase representations.
- **Multi-Task Learning:** Joint optimization combining MSE regression ($\text{p}K_d$) and BCE classification (binding activity).
- **Evaluation Suite:** Concordance Index (CI), Pearson $r$, Spearman $\rho$, AUROC, AUPR, Matthews Correlation Coefficient (MCC), and Expected Calibration Error (ECE).
- **Calibration & Reliability:** Post-hoc temperature scaling, Monte Carlo (MC) Dropout predictive uncertainty, Tanimoto chemical similarity applicability domain, and statistical significance testing.
- **Pre-Trained Model Fine-Tuning / Probing:** Integration with pre-trained chemical and protein language models (e.g., ChemBERTa-2 and ESM-2).

---

## Table of Contents

| # | Section |
|---|---------|
| 1 | Environment Setup |
| 2 | Transformer Architecture (from scratch) |
| 3 | DAVIS Dataset |
| 4 | Molecular Representations |
| 5 | Protein Representations |
| 6 | Dataset, DataLoaders & Model |
| 7 | Training Pipeline |
| 8 | Evaluation & Metrics |
| 9 | Calibration |
| 10 | Explainability (XAI) |
| 11 | Uncertainty Quantification |
| 12 | Statistical Validation |
| 13 | Pre-trained Model Fine-tuning |
| 14 | Results Summary |

---

## Quick Start

### Option 1: Google Colab (Recommended)
Click the **Open in Colab** badge at the top of this README, select a **T4 GPU** runtime (**Runtime > Change runtime type > T4 GPU**), and run the cells sequentially.

### Option 2: Local Environment
1. Clone the repository:
   ```bash
   git clone [https://github.com/Babakmamnoon/multimodal-transformer-dti-davis.git](https://github.com/Babakmamnoon/multimodal-transformer-dti-davis.git)
   cd multimodal-transformer-dti-davis
