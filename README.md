# Alzheimer's screening with a random forest in R
Adjusting the literature baseline for recall, the same random forest misses 16 (of 757 positive) cases instead of 61. An experiment in R on [Rabie El Kharoua's public synthetic Alzheimer's dataset](https://www.kaggle.com/datasets/rabieelkharoua/alzheimers-disease-dataset), written as a three-person team project for CSC 659-859 at San Francisco State University, Summer 2025.

## Results

| Cutoff (0 / 1) | Accuracy | Recall | Precision | Missed positives | Healthy flagged |
|---|---|---|---|---|---|
| 0.5 / 0.5 | 95.15% | 91.94% | 94.18% | 61 | 43 |
| 0.7 / 0.3 | 94.73% | 97.89% | 88.42% | 16 | 97 |

Lowering the positive threshold costs 0.42 points of accuracy and buys 45 fewer missed cases. For a first screening, a false positive costs one follow-up appointment while a false negative costs a delayed diagnosis. Given this, our hyper-parameter sweep ranks by recall, which selects 0.7 / 0.3 at mtry 10 with 3,000 trees out of 35 configurations.

## Reproducing

R 4.5.1 with `randomForest` (4.7-1.2) and `dplyr`.

```sh
Rscript export_results.R   # regenerates results/cutoff_comparison.csv and results/feature_importance.csv
Rscript ablation.R         # regenerates results/ablation.csv
```

## Limits: limited verification & synthetic dataset
- Trained on synthetic records. The label rate is 35% positive against roughly 0.3% in a real screening population, so we examine AUROC. There is also no subgroup fairness testing (dataset synthetic demographics).

## Contributions
- [vb4r.com/projects/alzheimers-screening](https://vb4r.com/projects/alzheimers-screening/) — short public version
- CSC 659, AI Explainability and Ethics at San Francisco State University (Summer 2025) 
- I led the team and wrote `project.R`: the model, hyperparameter tuning, evaluation metrics and the literature comparison. Along with tuning & evaluation, Ahmad Harris wrote the ethics and trustworthiness audit, and Juan Mora wrote the motivation and the database audit.

## References
Li, M., Liu, H., Li, Y., Wang, Z., Yuan, Y., & Dai, H. (2024). *Intelligent Diagnosis of Alzheimer's Disease Based on Machine Learning*. arXiv:2402.08539.

Tang, A. S., Rankin, K. P., Cerono, G., Miramontes, S., et al. (2024). *Leveraging electronic health records and knowledge networks for Alzheimer's disease prediction and sex-specific biological insights*. Nature Aging. doi:10.1038/s43587-024-00573-8

El Kharoua, R. (2024). *Alzheimer's Disease Dataset*. Kaggle. Attribution licence.
