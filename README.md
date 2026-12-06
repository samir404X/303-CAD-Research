# Compact Clinical Feature Sets for Coronary Artery Disease Classification

### Nested Cross-Validation and Multi-Cohort External Evaluation

## Project Overview

This research investigates the performance of machine learning models for Coronary Artery Disease (CAD) classification using progressively larger clinical feature sets.

The study evaluates model discrimination, calibration, external generalizability, decision-curve performance, and feature importance across multiple cohorts.

## Authors

- Md Fahim Hassan Samir
- Mirza Afif Uddin
- Sujon Rahman Mollick

**Supervisor:** Mohammad Manzurul Islam  
Associate Professor, Department of Computer Science and Engineering  
East West University, Bangladesh

## Research Objectives

- Compare compact and extended clinical feature sets.
- Evaluate multiple machine learning classifiers.
- Assess generalization across independent external cohorts.
- Examine probability calibration and clinical decision utility.
- Investigate feature importance and prediction errors.

## Dataset Overview

| Cohort | Role | Patients |
|---|---|---:|
| Cleveland | Development | 303 |
| Hungary | Primary external validation | 294 |
| Switzerland | Primary external validation | 123 |
| VA | Primary external validation | 200 |
| Z-Alizadeh | Exploratory cross-source evaluation | 303 |

## Feature Configurations

| Feature Set | Predictors |
|---|---|
| M0_Core | Age, Sex |
| M1_Clinical | Age, Sex, Blood Pressure |
| M2_Extended | Age, Sex, Blood Pressure, Fasting Blood Sugar indicator |

## Machine Learning Models

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (RBF kernel)

## Methodology

The research pipeline includes:

1. Data preprocessing and feature harmonization.
2. Nested stratified cross-validation.
3. Hyperparameter optimization.
4. Pooled out-of-fold evaluation.
5. Multi-cohort external validation.
6. Probability calibration using Platt scaling and isotonic regression.
7. Decision Curve Analysis (DCA).
8. Permutation importance and SHAP analysis.
9. Cohort-level error analysis.

## Evaluation Metrics

- ROC-AUC
- Average Precision
- Accuracy and Balanced Accuracy
- Sensitivity and Specificity
- Brier Score and Log Loss
- Calibration Intercept and Slope
- Matthews Correlation Coefficient
- Decision Curve Net Benefit

## Repository Structure

```text
303-CAD-Research/
│
├── paper/
│   ├── main.pdf
│   ├── main.tex
│   └── references.bib
│
├── notebooks/
├── src/
├── figures/
├── results/
├── docs/
│
├── README.md
└── .gitignore
```

## Research Paper

The final manuscript follows the IEEE conference paper format.

The paper, LaTeX source files, figures, and supporting research materials will be maintained in this repository.

## Data Availability and Privacy

Original datasets should be obtained from their respective published sources. Patient-level records and identifiable clinical information are not distributed through this repository.

Only appropriately reviewed, non-identifiable research outputs should be shared.

## Disclaimer

This project is an academic research study and is not intended to serve as a clinically validated diagnostic system.

---

**Institution:** East West University  
**Department:** Computer Science and Engineering  
**Location:** Dhaka, Bangladesh
