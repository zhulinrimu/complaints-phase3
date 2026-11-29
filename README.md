# Phase 3 — CFPB Consumer Complaint Database: comparative modelling study

Companion repository for `gti_phase3_report.pdf`.

- Phase 1: <https://github.com/zhulinrimu/complaints-phase1> (tag `phase-1-submission`)
- Phase 2: <https://github.com/zhulinrimu/complaints-phase2> (tag `phase-2-submission`)
- Phase 3 tag: `phase-3-submission`

## What this phase does

Builds on the frozen, leakage-safe target and split from Phase 2 and compares six
methods under a single controlled protocol on a 40,000-record reservoir sample:

| Method | Description |
|---|---|
| B0 | majority-class baseline |
| B1 | Product→Issue prior baseline |
| B2 | bag-of-words + multinomial Naive Bayes (same-frame anchor) |
| M1 | TF-IDF 1–2 gram + class-weighted Logistic Regression (selected) |
| M2 | word + char TF-IDF linear SVM |
| M3 | SVD + ExtraTrees (negative result) |

Plus four single-factor ablations of M1 (class weight, unigrams only, 800-char
truncation, Top-20+`__OTHER__` label domain), 500 paired bootstrap resamples,
subgroup audits, and a 30-case manual error review.

## Headline results (frozen test fold, n=5,937)

| Method | macro-F1 | 95% paired CI vs B2 |
|---|---|---|
| B2 | 0.1170 | — |
| **M1** | **0.2363** | **+0.1181 [0.1007, 0.1351]** |
| M2 | 0.2254 | +0.1078 [0.0906, 0.1245] |
| M3 | 0.0694 | −0.0467 [−0.0607, −0.0345] |

M1 is selected on five criteria: performance, interpretability, cost, robustness,
and stakeholder error cost. A4 scores higher (0.3817) but on a different label
domain and is therefore not comparable.

## Repository layout

- `configs/` — phase 3 configuration snapshot (seed, split, vocabulary, model hyperparameters)
- `results/` — reproduction commands and a summary of reported metrics
- `figures/` — the nine figures embedded in the submission report
- `reports/` — the submitted PDF report
- `phase3_work/` — analysis scripts (see the handover note in `results/README.md`)

## Setup

Python >= 3.11. Standard-library-only for data reconstruction; the analysis needs:

```bash
python -m pip install scikit-learn numpy scipy pandas psutil matplotlib
```

## Reproduction

```bash
python phase3_work/sample_40k.py      # rebuild the 40,000-row reservoir sample from complaints.csv.zip
python phase3_work/models.py          # six methods, paired bootstrap, ablations, subgroup & error analysis
python phase3_work/make_figures.py    # figures 1–3
python phase3_work/make_figures_v2.py # figures 4–9
```

The raw `complaints.csv.zip` is not versioned here (1.4 GB, contains unredacted
narratives). Obtain it from the CFPB Consumer Complaint Database. Phase 2's
frozen ID lists and LLM cache are public in the Phase 2 repository; note that the
Phase 3 re-sampling produces a **different** frozen split, so those IDs are not
same-frame with this phase's test fold.

## Privacy

All manual-review excerpts in the report are de-identified. No raw complaint text
is stored in this repository.
