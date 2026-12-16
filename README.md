# Insurance Customer Propensity

This analysis evaluates how well household characteristics rank customers by propensity to purchase a caravan insurance policy. For a campaign with limited contact capacity, the practical question is whether higher-scored households contain a greater share of potential buyers.

## Data and Evaluation

The historical Caravan file contains 5,822 rows and 86 columns, including the binary `Purchase` label. The notebook uses the first 1,000 rows for training and the remainder for testing. This row-order split matters when interpreting the results.

## Method

The notebook compares logistic regression, gradient boosting, and k-nearest neighbors. It reviews feature associations and class imbalance, reports ROC-AUC on the held-out rows, and illustrates confusion matrices at a 20% score threshold.

## Historical Results

| Model | Test ROC-AUC |
| --- | ---: |
| Logistic regression | 0.6946 |
| Gradient boosting | 0.6793 |
| KNN | 0.5737 |
| Random reference | 0.5000 |

## Interpretation

Logistic regression led the comparison. ROC-AUC measures ranking across thresholds. Campaign economics and minority-class precision at the actual contact volume would govern targeting decisions.

## Selected Visualizations

![Historical test ROC curves for all three classifiers](assets/test-roc.png)

The ROC curves sweep score thresholds. The 20% label in the historical plot refers to the operating point used for the separate confusion matrices.

The confusion matrices illustrate how a common cutoff can create different contact workloads. A live campaign would also need conversion economics and an assessment of score calibration.

![Historical confusion matrices at the 20% score threshold](assets/confusion-at-contact-threshold.png)

## Repository Structure

- [Purchase propensity and test-set ROC analysis](notebooks/caravan-propensity.ipynb)

## Reproducibility and Data Availability

Python dependencies were identified from the archived code and documented in [requirements.txt](requirements.txt). Historical package versions and runtime compatibility were not verified.

Input datasets are excluded. The experiments were not rerun during preparation. Reproduction would require access to the original inputs and environment.

## References and Attribution

Collaborative academic work by Daniela Martinez and Willross Hortua. The file is consistent with the Caravan adaptation documented in [ISLR 1.4](https://cran.r-project.org/web/packages/ISLR/ISLR.pdf) and [CoIL 2000](https://doi.org/10.24432/C5630S). The exact distribution channel of the archived CSV is unconfirmed. The examples report classifier-level results on the historical split.
