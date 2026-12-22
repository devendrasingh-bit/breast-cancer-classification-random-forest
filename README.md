# Breast cancer classification with Random Forest

[Analysis notebook](analysis.ipynb) · [Test metrics](results/metrics.csv) · [Validation folds](results/folds.csv) · [Devendra Singh on Kaggle](https://www.kaggle.com/devvimlesh)

Can a Random Forest distinguish benign and malignant samples using 30 measurements of cell nuclei? On a held-out set of 114 samples, the model classified **110 correctly (96.49%)**. Three of the four errors were malignant samples classified as benign.

![Confusion matrix showing 71 true negatives, one false positive, three false negatives and 39 true positives](results/confusion.png)

## What the scores tell us

Malignant is the positive class. At the default decision threshold, 39 of the 40 predictions labelled malignant were correct. The model identified 39 of the 42 malignant samples.

| Metric | Five-fold validation mean | Held-out test |
|---|---:|---:|
| Accuracy | 95.38% | 96.49% |
| Precision | 93.11% | 97.50% |
| Recall | 94.71% | 92.86% |
| F1 | 93.87% | 95.12% |
| ROC-AUC | 0.9873 | 0.9957 |

The test set contained 72 benign and 42 malignant samples. Specificity was 98.61% and average precision was 0.9934. The [ROC curve](results/roc.png) and [precision–recall curve](results/precision-recall.png) show how performance varies across thresholds.

## Decisions that shaped the analysis

- **Retain unusual measurements.** The 1.5 × IQR rule flagged at least one feature in 89 of 170 malignant training samples and 46 of 285 benign samples. Dropping every flagged row would have removed over half the malignant training examples.
- **Keep all 30 features.** Twenty-one feature pairs had an absolute training correlation of at least 0.90. Related measurements can carry overlapping information, making individual importance scores difficult to interpret.
- **Compare two importance measures.** `area_worst` accounted for 17.51% of impurity reduction. Shuffling `concave points_worst` caused the largest mean drop in test accuracy at 0.82 percentage points. One changed prediction moves accuracy by 0.88 points on this split. Treat small ranking differences cautiously.

[Compare importance scores](results/importance.csv) · [View the comparison chart](results/importance.png)

## Evaluation design

A stratified split reserved 114 of 569 observations for testing. Five-fold stratified cross-validation used the remaining 455 observations. The forest used 100 trees, a maximum depth of 5, balanced class weights, a minimum leaf size of 5 and at least 10 samples per split. The split, cross-validation and forest use seed 42.

The test-set error analysis and permutation scores describe the fitted model. Any follow-up feature or threshold selection should use training folds and a fresh evaluation set. This educational project has no external clinical validation and should not guide diagnosis or treatment.

## Run locally

Use Python 3.12 in a virtual environment. From the repository root, run

```bash
python -m pip install -r requirements.txt
python -m jupyter lab analysis.ipynb
```

Select the environment's Python kernel and run all cells in order. The notebook uses the dataset included in scikit-learn and writes aggregate results and charts to `results/`. It requires no GPU or separate dataset download. To reproduce the original Kaggle input checks, place `Breast Cancer_data.csv` next to the notebook. The CSV takes precedence.

The bundled version uses generated row numbers and an empty column to demonstrate the original CSV cleaning steps. Neither enters training. The loader maps scikit-learn's malignant label to M, then the notebook encodes M as 1.

## Data and authorship

Data from the [Breast Cancer Wisconsin (Diagnostic) dataset, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic). The repository includes no raw CSV.

Devendra Singh implemented the original classifier and ran the analysis on Kaggle. AI tools assisted with debugging, extended evaluation, visualizations, documentation and the offline GitHub edition. See Section 21 of the notebook for details.
