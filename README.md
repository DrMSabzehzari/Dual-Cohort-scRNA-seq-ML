# Arabidopsis Root Phenylpropanoid Dual-Cohort Study

Reproducible analysis repository accompanying:
*Leakage-free dual-cohort single-cell transcriptomics and explainable machine learning resolve phenylpropanoid biosynthesis bottlenecks in Arabidopsis thaliana roots* (prepared for *BMC Biotechnology*).

## Directory Structure
- `manuscript/` — Publication-ready Word manuscript (`.docx` with native OMML equations and embedded 300 DPI figures).
- `figures/` — Figures 1–6 in both 300 DPI PNG and vector PDF formats (Nature Publishing Group palette).
- `code/` — Analysis notebooks (`arabidopsis_dual_cohort_pipeline.ipynb`, `arabidopsis_robustness_validation.ipynb`), and figure builders.
- `tables/primary/` — Cross-cohort metrics, feature stability, IPTW balance audit, permutation FDR results, and parity checks.
- `tables/robustness/` — Leave-one-module-out ablations, pairwise interactions, negative controls, Q60–Q90 threshold sweep, continuous regression, calibration bins/diagnostics, and root-lineage stratification tables.
- `metadata/` — Environment specification (`environment.yml`, `requirements.txt`), raw checksums (`raw_checksums.csv`), and annotated TAIR candidates.

## Data Sources
- **E-GEOD-158761** (9,090 raw cells): https://www.ebi.ac.uk/gxa/sc/experiments/E-GEOD-158761
- **E-GEOD-141730** (14,961 raw cells): https://www.ebi.ac.uk/gxa/sc/experiments/E-GEOD-141730/results

## Reproducibility
- Global random seed: `20261219`
- Software: Python 3.11+ (`pandas 2.2.3`, `numpy`, `scanpy < 1.12`, `anndata`, `scikit-learn`, `scipy`, `statsmodels`, `matplotlib`).
