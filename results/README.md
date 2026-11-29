# Results and reproduction

## Reproduced headline numbers

All numbers below are reported in `reports/gti_phase3_report.pdf` and were computed
from `phase3_work/models.py` on the frozen 40,000-sample split described in
`configs/phase3.json`.

### Core comparison — frozen test fold, n = 5,937

| Method | macro-F1 | 95% CI | accuracy | balanced acc. | fit time | paired Δ vs B2 [95% CI] |
|---|---|---|---|---|---|---|
| B0 majority | 0.0071 | [0.0065, 0.0078] | 0.3458 | 0.0182 | 0.2 s | — |
| B1 Product prior | 0.0807 | [0.0738, 0.0884] | 0.4910 | 0.1844 | — | — |
| B2 BoW-NB | 0.1170 | [0.1065, 0.1281] | 0.3795 | 0.1557 | 76.4 s | — |
| M1 TF-IDF+LR | 0.2363 | [0.2188, 0.2499] | 0.2901 | 0.0824 | 76.0 s | +0.1181 [0.1007, 0.1351] |
| M2 word+char SVM | 0.2254 | [0.2080, 0.2400] | 0.4686 | 0.3154 | 16.0 s | +0.1078 [0.0906, 0.1245] |
| M3 SVD+ExtraTrees | 0.0694 | [0.0613, 0.0766] | 0.4344 | — | — | −0.0467 [−0.0607, −0.0345] |

### Four controlled ablations of M1

| Config | macro-F1 | Δ vs M1 | Interpretation |
|---|---|---|---|
| A1 no class weight | 0.1940 | −0.0423 | class weighting is essential |
| A2 unigrams only | 0.2239 | −0.0124 | bigrams give a small stable gain |
| A3 truncate 800 chars | 0.2285 | −0.0078 | truncation sensitivity limited |
| A4 Top-20 + `__OTHER__` (21 classes) | 0.3817 | +0.1454 | different label domain — not comparable |

### Subgroup highlights (M1)

- Credit reporting (n=3,818): 0.1112 — largest subgroup, lowest score
- Credit card (n=165): 0.2027
- 500–1499 chars: 0.3343 (best length band)
- Date second half: 0.2833 vs first half 0.3052 (temporal drift)

### Manual error review (30 representative cases)

A label-semantic overlap 14, B wording drift 3, C truncation/short input 4,
D consumer self-selected label noise 9; 2 cases carry a secondary long-tail tag T.
Cohen's kappa was not computed (one annotator only) — reported as a negative result.

## Handover note

The analysis scripts (`sample_40k.py`, `models.py`, `make_figures.py`,
`make_figures_v2.py`) and raw result files (`results.json`,
`manual_review_30.jsonl`, `wrong_cases.jsonl`, `disagreements.jsonl`) were produced
in the team's local `phase3_work/` workspace. They are not included in this
repository snapshot because that workspace was not part of the handed-over
materials. The report documents this as an identified engineering gap and assigns
a phase 4 task (T5: versioned handover manifest) to close it. All numeric results
and configurations needed to audit the report are preserved above and in
`configs/phase3.json`.
