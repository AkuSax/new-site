---
title: Quantum-chemical features for binding affinity prediction
where: Research code
year: 2026
repo: https://github.com/AkuSax/qcfm
weight: 60
summary: Tests whether AIMNet2 features improve affinity ranking for the protease KLK5. They did not improve on chemistry features alone.
---

This experiment tests whether features from AIMNet2, a neural network potential trained on quantum chemistry, improve the ranking of ligand affinity for the protease KLK5 beyond standard chemical features. The experiment plan was frozen before the run, which covered 1,464 model fits.

| Method | Pair MAE |
|---|---:|
| Chemistry features only | 0.599 |
| Quantum features only | 0.609 |
| Selected fusion | 0.656 |

Lower is better. The fusion did not meet the criteria set in advance. The main comparison has only 62 compounds and earlier KLK5 results informed the search, so the result does not extend to other targets.
