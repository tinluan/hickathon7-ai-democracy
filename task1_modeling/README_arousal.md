# Hi!ckathon 2026: arousal of parliamentary speeches without labels (leaderboard CCC 0.54)

The present code is developed during a contest called « HI!CKATHON » organized at the request of HEC Paris and Institut Polytechnique de Paris, in the context of the Hi ! PARIS Center. Licence: LGPL v3.

Everything is in one notebook, **`HICKATHON_AROUSAL_054_FINAL.ipynb`**. It rebuilds our final arousal submission (`y_test_aro_blend_ridge01.csv`, CCC 0.54) from the two provided CSV files. Each step is explained in the notebook.

| Step | Signal | Arousal CCC |
|---|---|---|
| A | Direct intensity index (provided features) | 0.39 |
| B / B' | Robust cue index v3 / same with spread ×1.5 (calibration probe) | 0.43 / 0.48 |
| C | Lexicon-blind student (TF-IDF ridge + XGBoost) with noise-aware shrinkage | 0.48 |
| D | BPE tokenizer and transformer pre-trained from scratch (MLM) | – |
| E / F | Multiple-instance sentence scorers v1 (per parliament) / v2 (with the index) | 0.12 / 0.41 |
| G | Equal-weight blend of three files | 0.50 |
| **H** | **Blend of A, B, C, E, F with weights solved from their leaderboard scores** | **0.54** |

## How to run

1. Put `x_train_final.csv` and `x_test_final.csv` next to the notebook, or set `DATA_DIR` in its first code cell. The data is not in this repository.
2. Install the requirements: `pip install -r requirements.txt`.
3. Run all cells on a machine with a GPU (steps D–F) and a few CPU cores. It takes about 2 to 2.5 hours. Every output is written to `outputs/`.
4. Optional: `SMOKE = True` runs every step on a small sample in a few minutes, as a code check.

## Reproducibility

- **Exact (CPU, deterministic):** steps A, B, C and G, and the blend formula. They give the submitted files to about 1e-13.
- **Close (GPU):** steps D–F train neural networks and are seeded, but GPU training is not bit-for-bit deterministic. Their files, and therefore the final blend, are close to the submitted ones rather than identical.
- **Frozen constants:** every constant is saved in `outputs/frozen_constants.json` and `outputs/student_teacher_stats.json`, so a speech gets the same prediction whether it is predicted alone or with the full test set.

## Rules and disclosures

- Only the provided data is used. The `nrc_*` and `ctx_*` features were computed by the organisers. No outside lexicon, labelled data, pretrained model or AutoML is used.
- **To disclose:**
  - The final blend weights are solved from the leaderboard scores of the five base files (art. 7 bis v).
  - The target's spread was measured with one probe submission.
- **Credits:**
  - Steps D–F and A reproduce the Kaggle notebooks `arousal_0_tokenizer_mlm`, `arousal_1_mil_v1_persource_cues` and `arousal_2_mil_v2_blend`.
  - Step C follows the lexicon-blind student + shrinkage approach published by another team (github.com/Guillaume-Bsst/Hi-ckathon), reimplemented from its description.
