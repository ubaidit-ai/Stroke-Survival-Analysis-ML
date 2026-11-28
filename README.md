
# Propensity-Matched Survival Analysis of Stroke Outcomes: A Causal Inference and Time-to-Event Approach


## Overview
In observational healthcare data, baseline characteristics such as bmi, age, glucose level can differ between cohorts, creating a confounding bias when evaluating risk factors. This project builds a Stroke Outcomes Survival Analysis using 'Propensity Score Matching' paired with 'Kaplan-Meier Survival Analysis' and 'Log-rank testing' on Publicly available stroke clinical records.

## Data Source
- **Primary target: ** 'stroke'
- **Task: ** Survival Analysis
- **Dataset Origin:** Publicly available Stroke Prediction Dataset(`healthcare-dataset-stroke-data.csv`).
- **Description:** Contains participants' demographic data and metabolic profile records.

## Research Question
Can Propensity Score Matching Reduce Confounding in Stroke Risk Analysis?

## Workflow

### Propensity Score Estimation: 
Fitted a 'Logistic Regression' model to standardized clinical covariates ("StandardScaler" strictly applied to model features) to estimate exposure probabilities without mutating raw columns downstream.

### 1:1 Nearest_Neighbor Matching: 
Propensity score proximity was used to estimate Matched exposed and unexposed individuals.

### Balance Diagnostic:
Evaluated pre-matching and post-matching propensity score overlapp using Kernal Density Estimate (KDE) Plots.

### Survival and Hyposthesis Testing: 
Estimated Stroke-free survival curve using 'KaplanMeierFitter' and tested cohort separation using 'logrank_test'. 
  
## Key Takeaways
1. Unmatched observations can overstate true association due to baseline confounding accross age and other metabolic profiles.
2. Checking post-match KDE overlap and interpreting survival curves and log-rank p-values helps separate confounding effects from direct risk patterns.



This is an educational research project, not a diagnostic tool or substitute for clinical assessment.
