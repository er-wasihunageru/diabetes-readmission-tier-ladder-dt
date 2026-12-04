\# Prediction-Time-Aware Risk Stratification and Patient-State Simulation for 30-Day Diabetic Readmission



Reproducible code, evaluation tables, vector figures, and completed TRIPOD+AI checklist accompanying:



> \*\* W. Ageru, Y. Dereje and T. Bloch\*\*, \*"A Prediction-Time-Aware Digital Twin Framework for 30-Day Hospital Readmission Risk Stratification in Type 2 Diabetes Using Explainable Machine Learning,"\* Department of AI, Big Data and Data Science, Marwadi University, Rajkot, Gujarat, India, 2026.



\## Overview



This repository implements a leakage-audited evaluation pipeline on \*\*69,970 deduplicated index hospitalizations\*\* from the UCI Diabetes 130-US Hospitals dataset (1999–2008), structured around:



\- \*\*Four-Tier Information-Availability Ladder (T0–T3):\*\* Registration (`T0`, 17 cols), baseline lab testing/elevation (`T1`, 25 cols), in-stay diagnoses and medication course (`T2`, 101 cols), and discharge-finalized records (`T3`, 108 cols), plus disposition ablations (`T3 - DischDisp`, `T2 + DischDisp Only`).

\- \*\*Clinical Baselines \& Dual-Family Resampling Audit:\*\* Exact Quan ICD-9-CM LACE index, `discharge\_disposition\_id`-only linear baseline, nominal-OHE calibrated logistic regression, and in-fold resampling screening across both LR and LightGBM (including `SMOTE + OOF-Platt`).

\- \*\*Calibration, Capacity Triage \& Fairness:\*\* Van Calster calibration hierarchy with bootstrap-bias-shifted 95% CIs for LOESS ICI and quantile ECE, Top-10%/20%/30% hospital alert-cap Decision Curve Analysis, ID-band shift (quintiles \& 20 vigintiles), 5-specialty LOSGO transfer, race/age fairness with formal two-sample bootstrap tests, and patient-level false-negative SMDs.

\- \*\*Open-Loop Patient-State Risk Simulator:\*\* Independent 32-feature DAG parity unit test (`0.00e+00` max discrepancy across all 69,970 rows), clinical vs. confounded scenario sensitivity, and non-circular `e1 -> y(e2)` forecasting across 3,213 unseen repeat-visit patients.



\## Repository Structure



```text

├── notebooks/

│   └── digital\_twin\_v7\_reproducible.ipynb   # Full end-to-end pipeline (SEED = 42)

├── tables\_v6/                               # Per-tier Optuna configs \& Phase 1–3 audit tables

├── tables\_v7/                               # Debiased ICI CIs, Quan LACE, ablations \& fairness CIs

├── figures\_v7/                              # Publication vector PDFs and 300-DPI PNGs

├── docs/

│   └── supplement.pdf                       # Completed TRIPOD+AI (2024) checklist \& appendix

├── requirements.txt

└── README.md

