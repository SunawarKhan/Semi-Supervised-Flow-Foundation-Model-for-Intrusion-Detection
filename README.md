# SSFM-IDS: Semi-Supervised Flow Foundation Model for Intrusion Detection

**Self-Supervised Foundation-Model-guided Semi-supervised Intrusion Detection for IoT networks (RT-IoT2022)**

**Authors:** Sunawar Khan, Talal Saeed

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-ee4c2c.svg)](https://pytorch.org/)
[![Dataset](https://img.shields.io/badge/Dataset-RT--IoT2022-green.svg)](https://www.kaggle.com/datasets/joebeachcapital/real-time-internet-of-things-rt-iot2022)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Overview

Labelling IoT traffic is slow and expensive, yet most intrusion detection systems (IDS) assume fully labelled training data. **SSFM-IDS** is built for the label-scarce setting: it uses only **1 %, 5 % or 10 %** of the training labels and gets close to a fully supervised model trained on 100 % of them.

The framework combines:

- **FlowFM**, a self-supervised tabular foundation encoder (an FT-Transformer). It is pre-trained on unlabelled flows with **masked-feature modelling (MFM)** and **SCARF contrastive (InfoNCE)** objectives.
- **Foundation teachers:** **TabPFN-v2** (an in-context tabular foundation model with a hierarchical scheme for more than 10 classes) together with a **LightGBM** teacher.
- **Consensus-FixMatch (CFM)** semi-supervised fine-tuning. It uses weak and strong views, self-adaptive class thresholds, a teacher–student consensus gate, teacher-fused pseudo-labels, a logit-adjusted loss for the long tail, and an EMA student.
- **Pseudo-label distillation** into a GBDT, combined in a **validation-weighted ensemble**.
- **Trustworthiness and deployment tools:** temperature scaling, **split-conformal prediction sets**, **zero-day (leave-one-attack-out) detection**, **SHAP** explanations with mitigation hints, and a lightweight **edge model** distilled to the top 20 SHAP features.

A **leakage-aware data curation** step runs first. It removes row-index leakage, duplicate flows, flows with conflicting labels and the shortcut source-port feature, which together keep RT-IoT2022 results from looking better than they really are.

## Pipeline

```
RT-IoT2022 CSV
   │
   ├─ S0  Leakage audit + curation (index column, duplicates, label conflicts, src-port, constant cols)
   ├─ S1  Label-scarcity protocol (1 % / 5 % / 10 % labelled, rest = unlabelled pool)
   ├─ S2  FlowFM self-supervised pre-training (MFM + SCARF InfoNCE)          ← no labels used
   ├─ S3  Foundation teachers: TabPFN-v2 (in-context) + LightGBM
   ├─ S4  Consensus-FixMatch fine-tuning of FlowFM (EMA student)
   ├─ S5  Consensus pseudo-label distillation → GBDT + validation-weighted ensemble
   ├─ S6  Temperature scaling + split-conformal prediction (marginal & class-conditional)
   ├─ S7  Zero-day detection (leave-one-attack-out) in the FlowFM embedding space
   ├─ S8  SHAP explanations, mitigation hints, edge distillation (top-20 features)
   └─ S9  Baselines, ablations, 3-seed statistics (mean ± std, bootstrap CI, McNemar)
```

## Repository structure

```
Semi-Supervised-Flow-Foundation-Model-for-Intrusion-Detection/
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
├── .gitignore
├── data/
│   └── README.md                      # how to obtain RT-IoT2022 (not redistributed)
├── notebooks/
│   └── SSFM_IDS_RT-IoT2022.ipynb      # original Kaggle notebook, with all outputs
├── src/
│   └── ssfm_ids.py                    # full pipeline as a standalone script
└── results/
    ├── figures/                       # Fig1–Fig11 (PNG)
    ├── tables/                        # result tables (CSV)
    └── logs/
        └── training_log.txt           # complete console log of the reported run
```

## Dataset

**RT-IoT2022**: real-time IoT network traffic with normal device traffic (ThingSpeak, MQTT, Wipro smart bulb) and several attacks (ARP poisoning, DoS/DDoS, Nmap scans, SSH brute force).

| Property | Value |
|---|---|
| Raw flows | 123,117 × 85 columns |
| Exact duplicate flows removed | 99,278 |
| Label-conflicting duplicates removed | 17 |
| **Curated unique flows** | **23,822** |
| Features | 79 numeric + 2 categorical |
| Classes | 12 |
| Split per seed | train 15,485 · val-select 1,790 · calibration 1,784 · test 4,763 |

The leakage audit shows that the row-index column `Unnamed: 0` **alone** gets 74.4 % accuracy in 5-fold CV, because the file is sorted by class. It is removed, along with the ephemeral source port (`id.orig_p`). See [`data/README.md`](data/README.md) for download instructions.

## Main results

Test set, 3 seeds (42, 7, 2024), **mean ± std in %**. Full table: [`results/tables/T2_summary_pretty.csv`](results/tables/T2_summary_pretty.csv).

| Labels | Method | Macro-F1 | Bal. Acc | MCC | Acc |
|---|---|---|---|---|---|
| 1 % | Two-pass RF + top-20 (prior work) | 81.39 ± 3.04 | 81.11 ± 3.27 | 94.19 ± 0.94 | 95.33 ± 0.76 |
| 1 % | LightGBM (supervised) | 80.63 ± 1.89 | 84.13 ± 6.21 | 93.55 ± 1.21 | 94.80 ± 0.97 |
| 1 % | Self-Training (LightGBM) | 80.72 ± 3.20 | 87.15 ± 4.39 | 92.41 ± 2.43 | 93.87 ± 1.95 |
| 1 % | Label Spreading (kNN graph) | 54.95 ± 2.24 | 49.80 ± 3.71 | 59.14 ± 3.55 | 63.74 ± 3.17 |
| 1 % | FT-Transformer (supervised, scratch) | 81.97 ± 0.95 | 83.34 ± 1.93 | 94.05 ± 0.48 | 95.20 ± 0.38 |
| 1 % | TabPFN-v2 (foundation, in-context) | 83.24 ± 0.74 | 87.32 ± 5.97 | 95.06 ± 0.28 | 96.02 ± 0.22 |
| 1 % | FlowFM-CFM student (ours) | 82.75 ± 1.25 | 85.71 ± 5.39 | 94.43 ± 0.67 | 95.49 ± 0.54 |
| 1 % | **SSFM-IDS (proposed)** | **83.78 ± 1.25** | **88.34 ± 5.55** | **95.12 ± 0.86** | **96.07 ± 0.69** |
| 5 % | LightGBM (supervised) | 84.31 ± 2.21 | 86.93 ± 5.40 | 96.27 ± 0.33 | 97.00 ± 0.27 |
| 5 % | TabPFN-v2 (foundation, in-context) | 86.10 ± 1.62 | 85.18 ± 2.42 | 96.53 ± 0.32 | 97.21 ± 0.26 |
| 5 % | **SSFM-IDS (proposed)** | **86.20 ± 1.98** | 85.03 ± 2.85 | **96.64 ± 0.45** | **97.30 ± 0.36** |
| 10 % | LightGBM (supervised) | 86.40 ± 1.73 | 85.37 ± 2.59 | 96.95 ± 0.25 | 97.56 ± 0.20 |
| 10 % | Self-Training (LightGBM) | 86.63 ± 2.06 | 87.90 ± 5.36 | 96.80 ± 0.22 | 97.43 ± 0.18 |
| 10 % | **SSFM-IDS (proposed)** | **86.89 ± 1.84** | 88.17 ± 5.76 | 96.92 ± 0.53 | 97.53 ± 0.43 |
| 100 % | LightGBM (upper bound) | 88.80 ± 1.00 | 88.55 ± 1.71 | 98.58 ± 0.24 | 98.86 ± 0.19 |

**Highlights**

- SSFM-IDS has the highest mean Macro-F1 at all three label budgets. With **1 % of the labels (171 flows)** it reaches 83.78 % Macro-F1 and 96.07 % accuracy.
- The consensus gate gives **pseudo-label precision of 99.0–99.8 %**, with 89–96 % of the unlabelled pool accepted ([`T13`](results/tables/T13_per_seed_pseudolabels_ensemble.csv)).
- **Conformal prediction:** at α = 0.05, marginal coverage is 95.6 % and class-conditional coverage is 96.2 % ([`T6`](results/tables/T6_conformal.csv)).
- **Zero-day detection:** mean leave-one-attack-out AUROC is **0.966** with FlowFM embeddings, against 0.952 with raw features ([`T7`](results/tables/T7_zero_day_LOAO_AUROC.csv)).
- **Edge model:** with 20 features it keeps Macro-F1 at 0.865 (full ensemble: 0.878). It is **6.5× smaller** (587 KB vs 3,832 KB) and **~8× faster** (12.4 µs vs 101.5 µs per flow) ([`T9`](results/tables/T9_edge_deployment.csv)).
- **Statistical tests** at 5 % labels (seed 42): McNemar shows a significant gain over supervised LightGBM (p = 0.0073) and over the FlowFM-CFM student alone (p = 0.0024) ([`T10`](results/tables/T10_statistical_tests.csv)).

### Ablation (1 % labels, Macro-F1 %)

| Variant | Macro-F1 | Bal. Acc | MCC |
|---|---|---|---|
| Full FlowFM-CFM student | 82.75 ± 1.25 | 85.71 ± 5.39 | 94.43 ± 0.67 |
| w/o FlowFM pre-training | 82.64 ± 1.54 | 85.16 ± 6.20 | 94.40 ± 0.62 |
| w/o semi-supervision (pre-train + FT only) | 80.92 ± 0.60 | 85.59 ± 4.63 | 93.39 ± 0.66 |
| w/o consensus gate | 80.92 ± 1.28 | 85.59 ± 5.41 | 93.48 ± 0.24 |
| w/o logit adjustment | 84.04 ± 1.35 | 85.93 ± 5.39 | 94.79 ± 0.58 |
| w/o teacher fusion | 79.30 ± 0.91 | 82.20 ± 2.41 | 91.99 ± 1.09 |
| **Full SSFM-IDS ensemble** | **83.78 ± 1.25** | **88.34 ± 5.55** | **95.12 ± 0.86** |

Teacher fusion and the consensus gate contribute the most. Removing logit adjustment raised student Macro-F1 slightly at the 1 % budget in this run.

## Figures

| | |
|---|---|
| ![Label efficiency](results/figures/Fig1_label_efficiency.png) **Fig. 1** Label-efficiency curves (Macro-F1, MCC) | ![Pre-training](results/figures/Fig2_FlowFM_pretraining.png) **Fig. 2** FlowFM self-supervised pre-training losses |
| ![Confusion matrix](results/figures/Fig3_confusion_matrix.png) **Fig. 3** SSFM-IDS confusion matrix (5 % labels) | ![Per-class F1](results/figures/Fig4_per_class_F1.png) **Fig. 4** Per-class F1 across methods |
| ![Ablation](results/figures/Fig5_ablation.png) **Fig. 5** Ablation study (1 % labels) | ![Pseudo-labels](results/figures/Fig6_pseudolabel_quality.png) **Fig. 6** Pseudo-label utilisation and precision |
| ![Calibration](results/figures/Fig7_calibration.png) **Fig. 7** Reliability before/after temperature scaling | ![Conformal](results/figures/Fig8_conformal.png) **Fig. 8** Conformal coverage (marginal and class-conditional) |
| ![Zero-day](results/figures/Fig9_zero_day.png) **Fig. 9** Zero-day leave-one-attack-out AUROC | ![t-SNE](results/figures/Fig10_tSNE_embeddings.png) **Fig. 10** t-SNE: raw features vs FlowFM embeddings |
| ![SHAP](results/figures/Fig11_SHAP_global.png) **Fig. 11** Global SHAP feature importance | |

## Result tables (`results/tables/`)

| File | Content |
|---|---|
| `T0_leakage_audit.csv` | Leakage audit (row-index leakage, duplicates, label conflicts, constant columns) |
| `T0b_class_distribution_curated.csv` | Class distribution after curation |
| `T2_summary_pretty.csv` | Main results: mean ± std (%) for all methods and label budgets |
| `T2_summary_mean_std_percent.csv` | Same results with mean and std in separate numeric columns |
| `T3_ablation.csv` | Ablation study (1 % labels) |
| `T4_per_class_report_proposed.csv` | Per-class precision / recall / F1 of SSFM-IDS (5 % labels, seed 42) |
| `T6_conformal.csv` | Conformal prediction: coverage, set size, singleton and analyst-review rates |
| `T7_zero_day_LOAO_AUROC.csv` | Zero-day AUROC per held-out attack (FlowFM vs raw features) |
| `T9_edge_deployment.csv` | Edge model vs full ensemble: Macro-F1, size, latency |
| `T10_statistical_tests.csv` | Bootstrap 95 % CI and McNemar tests vs baselines |
| `T11_FlowFM_pretraining_loss.csv` | Pre-training losses per epoch for each seed (total, MFM, InfoNCE) |
| `T12_student_validation_macroF1.csv` | Best validation Macro-F1 of each student / ablation variant |
| `T13_per_seed_pseudolabels_ensemble.csv` | Per-seed pseudo-label acceptance and precision, ensemble weights, temperature, test Macro-F1 |

All values come from the outputs of the reported run in the notebook. Running `src/ssfm_ids.py` also writes `T1_all_runs_raw.csv` (per-seed raw metrics), `T5_per_class_F1_methods.csv` and `T8_SHAP_mitigation_hints.csv`, and saves every figure as PDF as well as PNG at 300 dpi.

## How to run

### Option A: Kaggle (recommended, as in the paper)

1. Create a new Kaggle notebook and upload `notebooks/SSFM_IDS_RT-IoT2022.ipynb`.
2. Add the dataset **`joebeachcapital/real-time-internet-of-things-rt-iot2022`** through *Add Input*.
3. Set **Accelerator = GPU (T4/P100)** and **Internet = ON**. Internet is needed only to install the optional TabPFN-v2 teacher.
4. Run all cells. The full 3-seed run takes about **142 min** on a Tesla T4.

### Option B: Local

```bash
git clone https://github.com/SunawarKhan/Semi-Supervised-Flow-Foundation-Model-for-Intrusion-Detection.git
cd Semi-Supervised-Flow-Foundation-Model-for-Intrusion-Detection
pip install -r requirements.txt

# put RT_IOT2022.csv in ./data  (see data/README.md)
export SSFM_DATA_DIR=./data
export SSFM_OUT_DIR=./outputs
python src/ssfm_ids.py
```

Useful environment variables:

| Variable | Default | Meaning |
|---|---|---|
| `SSFM_DATA_DIR` | Kaggle input path | Folder containing the RT-IoT2022 CSV |
| `SSFM_OUT_DIR` | `./SSFM_IDS_outputs` | Where tables, figures and the pre-trained FlowFM checkpoint are written |
| `SSFM_QUICK` | `0` | Set to `1` for a fast smoke test (1 seed, very short schedules) |

Without a GPU, the script automatically switches to a reduced schedule with one seed. TabPFN-v2 is then skipped and the LightGBM teacher is used alone.

### Key hyper-parameters (top of `src/ssfm_ids.py`)

| Parameter | Value |
|---|---|
| Seeds | 42, 7, 2024 |
| Label budgets | 1 %, 5 %, 10 % (≥ 5 labelled flows per class) |
| FlowFM | d_model 64, 3 layers, 4 heads; mask rate 0.30, SCARF corruption 0.30, InfoNCE τ 0.2 |
| Pre-training | ≥ 15 epochs / ≥ 1,500 steps (50 epochs in the reported run), batch 512, OneCycle LR 1e-3 |
| CFM fine-tuning | 2,000 steps, labelled batch 256, μ = 3, λ_u = 1.0, fusion β = 0.5, τ ∈ [0.60, 0.95] |
| Pseudo-label distillation | confidence ≥ 0.90 with student–teacher agreement |
| Conformal | α = 0.05 (95 % target coverage) |
| TabPFN-v2 | `tabpfn==2.2.1`, context ≤ 4,000, 2 estimators |

## Reported environment

Python 3.13 · PyTorch 2.11 (CUDA 13.0) · LightGBM 4.6.0 · NumPy 2.1.3 · pandas 2.3.3 · NVIDIA Tesla T4 (Kaggle).

## Citation

If you use this code or these results, please cite:

```bibtex
@misc{khan2026ssfmids,
  author       = {Khan, Sunawar and Saeed, Talal},
  title        = {{SSFM-IDS}: Semi-Supervised Flow Foundation Model for Label-Efficient Intrusion Detection in IoT Networks},
  year         = {2026},
  howpublished = {\url{https://github.com/SunawarKhan/Semi-Supervised-Flow-Foundation-Model-for-Intrusion-Detection}}
}
```

Please also cite the RT-IoT2022 dataset:

> B. S. Sharmila and R. Nagapadma, "Quantized autoencoder (QAE) intrusion detection system for anomaly detection in resource-constrained IoT devices using RT-IoT2022 dataset," *Cybersecurity*, vol. 6, art. 41, 2023.

## License

Released under the [MIT License](LICENSE). The RT-IoT2022 dataset is subject to its own license and is not redistributed here.

## Contact

- **Sunawar Khan**: [GitHub @SunawarKhan](https://github.com/SunawarKhan)
- **Talal Saeed**
