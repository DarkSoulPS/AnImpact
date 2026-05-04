# AnImpact

A collection of Jupyter notebooks for the study of **data anonymization** — from foundational theory to practical evaluation.

---

## Notebooks

| # | Notebook | Topics |
|---|----------|--------|
| 01 | [Introduction to Anonymization](01_introduction_to_anonymization.ipynb) | Definitions, privacy risks, technique taxonomy, regulatory context (GDPR/HIPAA), privacy–utility trade-off |
| 02 | [Data Masking and Suppression](02_data_masking_and_suppression.ipynb) | Attribute & record suppression, value generalization, character masking, anatomization |
| 03 | [k-Anonymity](03_k_anonymity.ipynb) | Equivalence classes, generalization lattice, information loss vs k, limitations |
| 04 | [l-Diversity and t-Closeness](04_l_diversity_and_t_closeness.ipynb) | Distinct / entropy / recursive l-diversity, Earth Mover's Distance, t-closeness |
| 05 | [Differential Privacy](05_differential_privacy.ipynb) | ε-DP definition, sensitivity, Laplace / Gaussian / Exponential mechanisms, composition, local DP |
| 06 | [Synthetic Data Generation](06_synthetic_data_generation.ipynb) | Marginal synthesis, Gaussian copula, CTGAN overview, fidelity evaluation, privacy risks |
| 07 | [Re-identification Attacks](07_reidentification_attacks.ipynb) | Linkage attack, QI uniqueness analysis, attribute inference, membership inference, risk metrics |
| 08 | [Evaluation and Metrics](08_evaluation_and_metrics.ipynb) | Privacy metrics (k, l, t, prosecutor/journalist risk), utility metrics (IL, query error, KS), Pareto frontier |

## Recommended Reading Order

01 → 02 → 03 → 04 → 05 → 06 → 07 → 08

## Requirements

```
pandas
numpy
matplotlib
scipy
scikit-learn
```

Install with:

```bash
pip install pandas numpy matplotlib scipy scikit-learn
```

## Overview

Each notebook is self-contained and includes:
- Clear explanations of the core concepts
- Python implementations from scratch (no black-box libraries)
- Visualisations to build intuition
- Discussion of limitations and when to use each technique
