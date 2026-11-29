> « The present code is developed during a contest called « HI!CKATHON » organized at the request of HEC Paris and Institut Polytechnique de Paris, in the context of the Hi ! PARIS Center »

# Hi!ckathon #7 — Group 23: AI & Democracy

**Label-Free Weak Supervision and Bias-Corrected Emotionality Modeling Across Four Democratic Parliaments**

- **Team (Group 23):** Mahdi Bouafif, Stefano Ceresoli, Ala Ellefi, Ons Jdey, Rayene Tahar, Trong-Tin Tran
- **Context:** 7th Hi! PARIS Hi!ckathon (*AI & Democracy — From Parliamentary Speeches to Democratic Insights*, Nov 27–30, 2026) — [Hi! PARIS Center](https://www.hi-paris.fr/hickathon/) & official **Hi!ckathon #7 GitHub repository** (`https://github.com/hi-paris`)
- **License:** Open-source under **LGPL v3** (see [LICENSE](./LICENSE), per Contest Regulation Art. 10)

---

## Overview & Leaderboard Results

We estimate continuous speech-level **valence** (`valence_chunks_weighted_mean`) and **arousal** (`arousal_chunks_weighted_mean`) across **372,812** unlabelled test interventions from four legislatures (French *Assemblée nationale* and *Sénat*, UK *House of Commons*, and US *Congress*), trained on **869,896** speeches with **zero ground-truth labels**, zero pretrained models, zero external emotion datasets, and zero AutoML.

| Target | Leaderboard Lin's CCC | Key Pipeline Components | Notebook |
|---|---|---|---|
| **Valence** | **0.53** | Lexicon-blind Teacher-Student (`0.45`) + from-scratch 4-layer BPE chunk MIL with negation (`-0.3 z_neg`) & coverage shrinkage (`K=25.7`) -> 50/50 blend (`0.51`) + 20% topic-neutral SVD-debiased Skip-Gram Word2Vec lexicon | [`task1_modeling/hickathon_valence_complet.ipynb`](./task1_modeling/hickathon_valence_complet.ipynb) |
| **Arousal** | **0.54** | Header- & procedure-cleaned delivery cue indices (`0.39` -> `0.43`) + dispersion calibration (`σ=0.096`, `0.48`) + standalone 5-fold lexicon-blind student (`0.48`) + 4-layer BPE chunk MIL v1/v2 (`0.12` / `0.41`) -> 5-model covariance-ridge blend (`λ=0.1`) | [`task1_modeling/HICKATHON_AROUSAL_054_FINAL.ipynb`](./task1_modeling/HICKATHON_AROUSAL_054_FINAL.ipynb) |

---

## Repository Structure

```text
.
├── LICENSE                                         # GNU LGPL v3 + Contest Art. 10 notice
├── README.md                                       # Project overview & reproduction guide
├── requirements.txt                                # Python dependencies
├── task1_modeling/
│   ├── hickathon_valence_complet.ipynb             # Complete Valence training & 10,000-row eval pipeline (0.53 CCC)
│   ├── HICKATHON_AROUSAL_054_FINAL.ipynb           # Complete Arousal end-to-end pipeline (0.54 CCC)
│   └── README_arousal.md                           # Step-by-step documentation of the Arousal pipeline
└── deliverables/
    ├── scientific_paper_hi7_group23.pdf            # 2-page Scientific Paper (Sections I, III, IV)
    ├── WhiteBookTask2.pdf                          # 1-page White Book (Section II: Societal Impact & Use Case)
    └── sub_final_hi7_group23.csv                   # Final combined test predictions (372,812 rows)
```

---

## Installation & How to Run

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Provide the organizer challenge files locally** (not stored in this repository):
   - Place `x_train_final.csv`, `x_test_final.csv`, `y_test_zero.csv`, `dictionnaire_thematiques_parlement.xlsx` (and optionally `x_Italia.csv`) in the configured data directory (`HICKATHON_SOURCE_DATA` / `DATA_DIR`).
3. **Run Valence (`task1_modeling/hickathon_valence_complet.ipynb`):**
   - `MODE = "train"` retrains all stages from scratch (~2.5 hours on an HFactory GPU instance) and saves frozen constants/artifacts to `artifacts_final/`.
   - `MODE = "eval"` (`EVAL_ROWS = 10000`) reloads frozen artifacts and predicts the first 10,000 test speeches row-wise for live code assessment.
   - Setting environment variable `SMOKE=1` runs a fast end-to-end check on a small sample.
4. **Run Arousal (`task1_modeling/HICKATHON_AROUSAL_054_FINAL.ipynb`):**
   - Runs Steps A–H in sequence (~2–2.5 hours on one GPU + CPU cores) and writes rebuilt base files, `y_test_aro_blend_ridge01.csv`, and frozen constants (`outputs/frozen_constants.json`) verifying row-wise 10,000-row equivalence (`< 1e-9`).
   - Set `SMOKE = True` in Cell 1 for a fast end-to-end smoke check.

---

## Compliance, Credits & Ethical Safeguards

- **Rule Compliance (Art. 7, 7 bis, 7 ter):** Only organizer-provided data and companion columns are used. Every tokenizer, embedding space, and Transformer encoder is trained from scratch on the contest speeches without pretrained weights, external lexicons, scraping, paid APIs, or AutoML.
- **Methodological Disclosures & Credits:**
  - The lexicon-blind student and empirical-Bayes shrinkage formulation builds on the approach published by `Guillaume-Bsst/Hi-ckathon`.
  - Leaderboard dispersion calibration probes and Arousal Step H's covariance-solved ridge weights are documented in full in [`deliverables/scientific_paper_hi7_group23.pdf`](./deliverables/scientific_paper_hi7_group23.pdf) (§IV.2).
- **Ethical Safeguard (Art. 7 bis iv):** All outputs are strictly experimental and pedagogical. Models and analyses operate at aggregate institutional and thematic levels and must never be used to profile, rank, or attribute intentions or opinions to named individuals.
