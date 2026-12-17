# Diabetes Risk Classification using Random Forest and XGBoost

**Author:** Bharath
**Student ID:** 25021044
**Project framing:** School health program targeting

## Overview

This repository holds the code for a short machine learning project that trains and compares a Random Forest classifier and an XGBoost classifier on a provided diabetes screening dataset. Two notebooks are included, each one developed with the help of a different generative AI assistant (ChatGPT and Claude).

**Headline metric:** macro-averaged F1 score (chosen because of class imbalance and asymmetric clinical error costs).
**Imputation:** Multiple Imputation by Chained Equations (MICE) with a Bayesian ridge estimator, placed inside a scikit-learn `Pipeline` so it is refit on training folds only (no data leakage).
**Hyperparameter tuning:** `RandomizedSearchCV` over 100 iterations with 5-fold stratified cross-validation, scored on macro F1.
**Train/test splits:** 85/15 and 65/35, both stratified on the outcome, with a fixed random seed of **83** for full reproducibility.

## Repository structure

```
.
├── README.md                                   # this file
├── LICENSE                                     # MIT
├── requirements.txt                            # Python dependencies
├── 25021044_chatgpt_code.ipynb                 # notebook developed with ChatGPT
├── 25021044_claude_code.ipynb                  # notebook developed with Claude
├── 25021044_report.docx                        # the written report (6 pages, 12pt Arial)
├── data/
│   └── MLNN_assignment_data_2026A.xlsx         # the dataset (loaded by both notebooks)
├── figures/                                    # PNG copies of every figure in the report
│   ├── figure_1_class_balance.png
│   ├── figure_2_feature_distributions.png
│   ├── figure_3_correlation_matrix.png
│   ├── figure_4_confusion_matrices.png
│   ├── figure_5_rf_learning.png
│   ├── figure_6_xgb_loss.png
│   └── figure_7_feature_importance.png
├── genai_chats/                                # PDFs of the ChatGPT & Claude sessions
│   ├── chatgpt_session.pdf
│   └── claude_session.pdf
└── .gitignore
```

## Run in Google Colab

Open either notebook with one click. Both install missing packages on first run and run end-to-end without manual edits.

[![Open ChatGPT notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bharath-25021044/MLNN-diabetes-classification/blob/main/25021044_chatgpt_code.ipynb)

[![Open Claude notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bharath-25021044/MLNN-diabetes-classification/blob/main/25021044_claude_code.ipynb)

Easiest way to run from Colab — clone the repo into the session, then run top-to-bottom:

```bash
!git clone https://github.com/bharath-25021044/MLNN-diabetes-classification.git
%cd MLNN-diabetes-classification
```

## Run locally

1. Install Python 3.10 or newer.
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open either notebook in Jupyter or VS Code.
4. Run each notebook from top to bottom.

## Reproducibility

Every random operation uses `random_state=83`. The two train/test splits are stratified on the outcome label; the 5-fold cross-validation inside `RandomizedSearchCV` uses the same seed and a `StratifiedKFold` splitter. Re-running either notebook will reproduce every number in the report exactly.

## Headline results

| Model | Split | Accuracy | F1 (macro) | ROC-AUC | Positive recall |
|-------|-------|----------|------------|---------|-----------------|
| Random Forest | 85/15 | 0.7778 | 0.7632 | 0.8440 | 0.7561 |
| **XGBoost**   | 85/15 | **0.7863** | **0.7733** | 0.8357 | **0.7805** |
| Random Forest | 65/35 | 0.7463 | 0.7254 | 0.8268 | 0.6737 |
| **XGBoost**   | 65/35 | 0.7426 | **0.7313** | **0.8318** | 0.7684 |

**Winning model on the headline metric:** tuned **XGBoost** at both splits.
**Top three features:** glucose → BMI → serum insulin.

## License

MIT License. See `LICENSE` for the full text.
