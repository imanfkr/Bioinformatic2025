# Bioinformatic2025
Bioinformatics course project repo with an end-to-end, reproducible workflow: data preprocessing, algorithm/ML implementation, experiments, evaluation metrics, and result visualization using public datasets. Includes well-documented notebooks/scripts for easy reruns and extension.
# Bioinformatic2025 — PLpro Binder Prediction (Reproduction + Extension)

This repository contains my Bioinformatics course project focused on **reproducing** and **extending** the paper:

**Varghese et al., “Integrating Molecular Dynamics, Molecular Docking, and Machine Learning for Predicting SARS-CoV-2 Papain-like Protease (PLpro) Binders”, Molecules (2025).** :contentReference[oaicite:0]{index=0}

The original study integrates:
- Long-timescale **molecular dynamics (MD)** on PLpro–ligand complexes, followed by **k-means clustering** to extract representative conformations :contentReference[oaicite:1]{index=1}  
- **Molecular docking** (AutoDock Vina) against representative structures :contentReference[oaicite:2]{index=2}  
- A **Random Forest (RF)** classifier trained on **30 docking scores per compound** (top 5 poses × 6 representative structures) :contentReference[oaicite:3]{index=3}  
- Screening **1107 FDA-approved drugs** and filtering by prediction confidence and applicability domain :contentReference[oaicite:4]{index=4}

---

## Goals
1. **Reproduce the paper pipeline** end-to-end (as faithfully as possible).
2. **Propose and implement an improvement** on top of the reproduced baseline.
3. Publish all code, experiment configs, and results in a clean, reproducible form.

---

## What’s in this repo (planned)
- `src/` Core Python code (data, docking parsing, ML, evaluation)
- `scripts/` CLI scripts (prepare → train → evaluate → screen)
- `notebooks/` Analysis + figures (course report friendly)
- `configs/` Reproducible experiment configs
- `results/` Metrics, plots, model artifacts (usually gitignored; use release assets if large)
- `data/` Minimal metadata + download scripts (do not commit large binaries)

> Note: MD trajectories / large docking outputs can be huge. Prefer Git LFS, GitHub Releases, or external storage with checksums.

---

## Baseline (Paper Summary)
- Training set: **127 compounds** (58 binders, 69 non-binders) :contentReference[oaicite:5]{index=5}  
- Structures: PLpro PDB **7LBR** (S4 site) and **7QCI** (SUb2 site) :contentReference[oaicite:6]{index=6}  
- Model: RF; reported LOOCV accuracy ~**0.764** :contentReference[oaicite:7]{index=7}  

---

## My Extension (TODO)
I will improve the reproduced baseline by adding:
- **TODO: your idea** (e.g., probability calibration + threshold tuning to improve sensitivity; additional features beyond docking scores; alternative models; better applicability-domain estimation; apo-protein MD analysis, etc.)

The paper itself notes potential gains from **threshold tuning** and **probabilistic calibration** to reduce false negatives in early-stage screening :contentReference[oaicite:8]{index=8}.

---

## Quickstart (TODO)
```bash
# 1) Create environment
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# 2) Prepare inputs (structures + ligands)
python scripts/prepare_data.py --config configs/base.yaml

# 3) Train + evaluate (LOOCV)
python scripts/train_rf.py --config configs/base.yaml
python scripts/evaluate.py --config configs/base.yaml

# 4) Screen FDA-approved drugs (if included)
python scripts/screen_fda.py --config configs/base.yaml
