# IFEST DAC 2026

## Overview

Technical archive for both rounds of **IFEST DAC 2026**. The qualifying round solves Indonesian news headline-body matching (binary classification, **Macro F1**, no pretrained weights allowed). The final round (**D-RIVER**) predicts next-month water-stress risk for U.S. HUC12 watersheds using a 12-month history (**Average Precision**). Note: competition datasets and external lexicons are not included in this archive.

## Features

- **Qualifying Round (Headline Matching)**:
  - Lexical overlap, entity, number, negation, alignment, and retrieval feature engineering.
  - From-scratch **GRU cross-encoder** (complying with the no-pretrained-weights rule).
  - Multi-seed ensemble of **LightGBM**, **XGBoost**, and **CatBoost** with OOF Macro F1 threshold tuning.
- **Final Round (D-RIVER Water-Stress Risk)**:
  - Mixed number format parsing, climate unit inconsistency detection, and within-row ratios to handle test-set scale shifts.
  - 4-member ensemble combining **LightGBM** and three **RealMLP** models trained on distinct ordinal targets (4 seeds each).
  - Top-100 inspection ranking achieving **93.0%** positive rate vs. **24.6%** random inspection (from the final presentation).

## Solution Architecture

### Qualifying Round

```mermaid
flowchart LR
    A["Headline + Body<br/>(no pretrained weights)"] --> B["Text Cleaning & Features<br/>(lexical, entity, numbers, negation, retrieval)"]
    A --> C["From-Scratch<br/>GRU Cross-Encoder"]
    B --> D["GBDT Ensemble<br/>LightGBM | XGBoost | CatBoost (2 seeds each)"]
    C --> D
    D --> E["Score Averaging &<br/>OOF Macro F1 Threshold"]
    E --> F["Binary Predictions (id, label)"]
```

### Final Round (D-RIVER)

```mermaid
flowchart LR
    A["12-Month Watershed History<br/>(HUC12, ~378k train rows)"] --> B["Unit Harmonization &<br/>Within-Row Ratio Features"]
    B --> C["LightGBM<br/>(4 seeds)"]
    B --> D["3x RealMLP Models<br/>(ordinal targets, 4 seeds each)"]
    C --> E["Equal-Weight<br/>Ensemble Average"]
    D --> E
    E --> F["Risk Score (0..1)<br/>& Inspection Ranking"]
```

## Project Structure

```text
penyisihan/
  notebooks/
    psi-1_notebook.ipynb                Qualifying round pipeline
final/
  notebooks/
    Final_DAC_2026_psi-1.ipynb          Final round D-RIVER pipeline
  GUIDEBOOK DAC IFEST 2026.md           Official guidebook covering both rounds
  README.md                             Final round validation & input notes
DATA.md                                 Qualifying round data inventory
README.md                               Repository summary
```

## Dependencies & Prerequisites

- **Python 3** with **Jupyter Notebook**.
- ML libraries required by the notebooks (LightGBM, XGBoost, CatBoost, PyTorch / RealMLP, scikit-learn, pandas, numpy).
- **Datasets (not archived here)**:
  - Qualifying round: `train.csv`, `test.csv`, `sample_submission.csv` under `data/`, plus Indonesian lexicons under `data/external_data/`.
  - Final round: `train.csv`, `test_public.csv`, `sample_submission.csv` at the configured `Settings.DATA_DIR`.

## How to Run

1. Place the required competition CSVs (and lexicons for the qualifying round) in the expected directories listed above.
2. For the qualifying round, run [penyisihan/notebooks/psi-1_notebook.ipynb](penyisihan/notebooks/psi-1_notebook.ipynb).
3. For the final round, configure `Settings.DATA_DIR` and run [final/notebooks/Final_DAC_2026_psi-1.ipynb](final/notebooks/Final_DAC_2026_psi-1.ipynb) to generate `submission.csv`.

See [DATA.md](DATA.md) and [final/README.md](final/README.md) for additional dataset and validation details.

## Contributor

**Team PSI-1**

| Name | Student ID |
| --- | ---: |
| Muhammad Aufar Rizqi Kusuma | 13524061 |