# Sample size for AI-assisted upper GI endoscopy

A single-page calculator that estimates how many subjects to enrol in a trial testing whether AI raises the per-cancer sensitivity of upper GI endoscopy (default: 90% → 95%).

**Open the calculator:** https://atpinto.github.io/ugie-sample-size/

## What it computes

- **Tandem design** (both exams on every subject): the number of subjects with gastric cancer needed for the exact conditional McNemar test, given the overlap of cancers missed by the two exams. It falls back to Connor's (1987) approximation when the exact search would be too large.
- **Parallel design** (one exam per arm): the number of subjects with cancer needed per arm, from the Fleiss formula with continuity correction.
- **Enrolment** = cancers needed ÷ (prevalence × (1 − drop-out)), rounded up. For the parallel design this is per arm.

Built-in prevalences:

| Population | Prevalence (95% CI) | Source |
|---|---|---|
| FIT-positive | 0.8% (0.4–1.6) | Shah et al., Gastrointest Endosc 2023 |
| After endoscopic resection | 5.2% (2.2–8.3) | derived from Ortigão et al., Endoscopy 2022 |

Default settings: α = 0.05 (two-sided, fixed), 80% power, 10% drop-out.

## Running it

The calculator is one self-contained `index.html` file: open it in a browser or serve it from any static host. It loads only the Figtree font from Google Fonts.
