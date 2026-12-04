# Prediction-Time-Aware Risk Stratification and Patient-State Simulation for 30-Day Diabetic Readmission

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24826930.svg)](https://doi.org/10.5281/zenodo.24826930)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Reproducible code, evaluation tables, vector figures, and completed TRIPOD+AI (2024) checklist accompanying:

> **Y. Dereje, W. Ageru, and T. Bloch**, *"A Prediction-Time-Aware Digital Twin Framework for 30-Day Hospital Readmission Risk Stratification in Type 2 Diabetes Using Explainable Machine Learning,"* Department of AI, Big Data and Data Science, Marwadi University, Rajkot, Gujarat, India, 2026.

## Overview

This repository implements a leakage-audited evaluation pipeline on **69,970 deduplicated index hospitalizations** from the UCI Diabetes 130-US Hospitals dataset (1999–2008), structured around:

- **Four-Tier Information-Availability Ladder (T0–T3):** Registration (`T0`, 17 cols), baseline lab testing/elevation (`T1`, 25 cols), in-stay diagnoses and medication course (`T2`, 101 cols), and discharge-finalized records (`T3`, 108 cols), plus disposition ablations (`T3 - DischDisp`, `T2 + DischDisp Only`).
- **Clinical Baselines & Dual-Family Resampling Audit:** Exact Quan ICD-9-CM LACE index, `discharge_disposition_id`-only linear baseline, nominal-OHE calibrated logistic regression, and in-fold resampling screening across both LR and LightGBM (including `SMOTE + OOF-Platt`).
- **Calibration, Capacity Triage & Fairness:** Van Calster calibration hierarchy with bootstrap-bias-shifted 95% CIs for LOESS ICI and quantile ECE, Top-10%/20%/30% hospital alert-cap Decision Curve Analysis, ID-band shift (quintiles & 20 vigintiles), 5-specialty LOSGO transfer, race/age fairness with formal two-sample bootstrap tests, and patient-level false-negative SMDs.
- **Open-Loop Patient-State Risk Simulator:** Independent 32-feature DAG parity unit test (`0.00e+00` max discrepancy across all 69,970 rows), clinical vs. confounded scenario sensitivity, and non-circular `e1 -> y(e2)` forecasting across 3,213 unseen repeat-visit patients.

## Repository Structure

```text
├── notebooks/
│   └── digital-twin-v7-reproducible.ipynb   # Full end-to-end pipeline (SEED = 42)
├── tables_v6/                               # Per-tier Optuna configs & Phase 1-3 audit tables
├── tables_v7/                               # Debiased ICI CIs, Quan LACE, ablations & fairness CIs
├── figures_v7/                              # Publication vector PDFs and 300-DPI PNGs
├── docs/
│   └── supplement.pdf                       # Completed TRIPOD+AI (2024) checklist & appendix
├── requirements.txt
├── LICENSE
└── README.md
```

## Quick Start

1. **Download the dataset** from the UCI Machine Learning Repository:
   - Clore et al., *Diabetes 130-US Hospitals for Years 1999–2008*, DOI: [10.24432/C5230J](https://doi.org/10.24432/C5230J)
   - Place `diabetic_data.csv` in the repository root directory.
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the notebook:** Launch Jupyter (`jupyter notebook`) or VS Code from the repository root and execute `notebooks/digital-twin-v7-reproducible.ipynb` (`SEED = 42`).

## Key Summary Results (Held-Out Test Set, N = 13,994; 8.97% Prevalence)

| Model / Tier | Test ROC-AUC (95% CI) | Test PR-AUC (95% CI) | Logit Slope | Top-30% Recall / PPV |
| :--- | :---: | :---: | :---: | :---: |
| Quan LACE Baseline | 0.5523 [0.5361, 0.5691] | 0.1042 [0.0968, 0.1132] | 0.843 | 33.3% / 10.9% |
| DischDisp-Only Baseline | 0.5892 [0.5729, 0.6069] | 0.1370 [0.1248, 0.1502] | 0.983 | 47.8% / 12.3% |
| T0 Registration LightGBM | 0.5844 [0.5674, 0.6019] | 0.1367 [0.1234, 0.1529] | 1.001 | 42.4% / 12.1% |
| T2 In-Stay LightGBM | 0.6122 [0.5949, 0.6289] | 0.1439 [0.1309, 0.1607] | 1.029 | 44.6% / 13.0% |
| T3 Discharge LR (Nom-OHE) | 0.6469 [0.6296, 0.6632] | 0.1704 [0.1552, 0.1880] | 0.974 | 47.4% / 14.7% |
| **T3 Discharge LightGBM (OOF-Platt)** | **0.6508 [0.6348, 0.6678]** | **0.1852 [0.1680, 0.2054]** | **1.012** | **49.6% / 14.8%** |

## Citation & License

Released under the [MIT License](LICENSE). If you use this code or appendix, please cite the permanent Zenodo archive ([10.5281/zenodo.24826930](https://doi.org/10.5281/zenodo.24826930)) and the UCI dataset ([10.24432/C5230J](https://doi.org/10.24432/C5230J)):

```bibtex
@software{dereje_ageru_2026_readmission_dt,
  author       = {Dereje, Yeabsira and Ageru, Wasihun and Bloch, Tarannum},
  title        = {Prediction-Time-Aware Risk Stratification and Patient-State Simulation for 30-Day Diabetic Readmission (v1.0.0)},
  year         = 2026,
  publisher    = {Zenodo},
  version      = {v1.0.0},
  doi          = {10.5281/zenodo.24826930},
  url          = {[https://doi.org/10.5281/zenodo.24826930](https://doi.org/10.5281/zenodo.24826930)}
}
```
