# Prediction-Time-Aware Risk Stratification and Patient-State Simulation for 30-Day Diabetic Readmission

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24826929.svg)](https://doi.org/10.5281/zenodo.24826929)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Reproducible code, evaluation tables, vector figures, and the official 27-item (52 sub-item) TRIPOD+AI (2024) checklist accompanying:

> **W. Ageru, Y. Dereje, and T. Bloch**, *"A Prediction-Time-Aware Digital Twin Framework for 30-Day Hospital Readmission Risk Stratification in Type 2 Diabetes Using Explainable Machine Learning,"* Department of AI, Big Data and Data Science, Marwadi University, Rajkot, Gujarat, India, 2026.

## Overview

This repository implements a leakage-audited evaluation pipeline on **69,970 deduplicated index hospitalizations** from the UCI Diabetes 130-US Hospitals dataset (1999-2008), structured around:

- **Four-Tier Information-Availability Ladder (T0-T3):** Registration (`T0`, 17 cols), baseline lab testing/elevation (`T1`, 25 cols), in-stay diagnoses and medication course (`T2`, 101 cols), and discharge-finalized records (`T3`, 108 cols), plus disposition ablations (`T3 - DischDisp`, `T2 + DischDisp Only`).
- **Clinical Baselines & Dual-Family Resampling Audit:** Quan-mapped LACE variants (3 diagnoses: van Walraven/Schneeweiss weights and original Charlson weights), `discharge_disposition_id`-only linear baseline, nominal-OHE calibrated logistic regression, and in-fold resampling screening across both LR and LightGBM (including `SMOTE + OOF-Platt`).
- **Calibration, Matched-Alert Triage & Fairness:** Van Calster calibration hierarchy with bootstrap-bias-shifted 95% CIs for LOESS ICI and quantile ECE, matched-alert-volume triage (exact 100/200/300 alerts per 1,000 via 100-seed tie-breaking) and common-threshold DCA, ID-band shift (quintiles, 20 vigintiles, and excluding V20), 5-specialty LOSGO transfer, race/age fairness with formal two-sample bootstrap tests, and patient-level false-negative SMDs.
- **Open-Loop Patient-State Risk Simulator:** Independent 32-feature DAG parity unit test across all 69,970 unperturbed + 2,067 perturbed scenario rows (`0.00e+00` max discrepancy), clinical vs. confounded scenario sensitivity, and non-circular `e1 -> y(e2)` forecasting across 3,213 unseen repeat-visit patients.

## Repository Structure

```text
├── notebooks/
│   └── digital-twin-v7-reproducible.ipynb   # Clean end-to-end pipeline (SEED = 42, outputs cleared)
├── tables_v6/                               # Per-tier Optuna configs & Phase 1-3 audit tables
├── tables_v7/                               # Debiased ICI CIs, ablations, fairness CIs & vigintiles
├── tables_v8/                               # Matched-alert-volume capacity audit & v8 checks
├── figures_v7/                              # Publication vector PDFs and 300-DPI PNGs (incl. fig06_v8)
├── docs/
│   └── supplement.pdf                       # Official 27-item TRIPOD+AI checklist & appendix
├── requirements.txt                         # Pinned Python package versions
├── LICENSE
└── README.md
```

## Quick Start & Run Order

1. **Download the dataset** from the UCI Machine Learning Repository:
   - Clore et al., *Diabetes 130-US Hospitals for Years 1999-2008*, DOI: [10.24432/C5230J](https://doi.org/10.24432/C5230J)
   - Place `diabetic_data.csv` in the repository root directory.
2. **Install pinned dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the notebook in order:** Launch Jupyter (`jupyter notebook`) or VS Code from the repository root, open `notebooks/digital-twin-v7-reproducible.ipynb`, and run all cells sequentially (`SEED = 42`).

## Key Summary Results (Held-Out Test Set, N = 13,994; 8.97% Prevalence)

| Model / Tier | Test ROC-AUC (95% CI) | Test PR-AUC (95% CI) | Logit Slope | Exact 30% Cap (300/1k) Recall / PPV |
| :--- | :---: | :---: | :---: | :---: |
| LACE (van Walraven/Quan, 3 dx) | 0.5449 [0.5294, 0.5612] | 0.0997 [0.0931, 0.1078] | 0.726 | 34.8% / 10.4% |
| DischDisp-Only Baseline | 0.5892 [0.5729, 0.6069] | 0.1370 [0.1248, 0.1502] | 0.983 | 43.3% / 12.9% |
| T0 Registration LightGBM | 0.5844 [0.5674, 0.6019] | 0.1367 [0.1234, 0.1529] | 1.001 | 40.6% / 12.1% |
| T2 In-Stay LightGBM | 0.6122 [0.5949, 0.6289] | 0.1439 [0.1309, 0.1607] | 1.029 | 44.1% / 13.2% |
| T3 Discharge LR (Nom-OHE) | 0.6469 [0.6296, 0.6632] | 0.1704 [0.1552, 0.1880] | 0.974 | 48.4% / 14.5% |
| **T3 Discharge LightGBM (OOF-Platt)** | **0.6508 [0.6348, 0.6678]** | **0.1852 [0.1680, 0.2054]** | **1.012** | **49.6% / 14.8%** |

*\*Primary LACE baseline unified on van Walraven/Quan (3 dx); see `docs/supplement.pdf` for complete audit tables.*

## Citation & License

Released under the [MIT License](LICENSE). If you use this code or appendix, please cite the permanent Zenodo archive ([10.5281/zenodo.24826929](https://doi.org/10.5281/zenodo.24826929)) and the UCI dataset ([10.24432/C5230J](https://doi.org/10.24432/C5230J)):

```bibtex
@software{ageru_dereje_2026_readmission_dt,
  author       = {Ageru, Wasihun and Dereje, Yeabsira and Bloch, Tarannum},
  title        = {Prediction-Time-Aware Risk Stratification and Patient-State Simulation for 30-Day Diabetic Readmission},
  year         = 2026,
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24826929},
  url          = {https://doi.org/10.5281/zenodo.24826929}
}
```
