# Hospital Readmission Risk Prediction

## Project Team

- **Michel Mpundu Mwengwe**
- **Paul Kapya Mwengwe**

**Course:** Graduate Principles of Data Science  
**Project:** Project 10 — Hospital Readmission Risk Prediction  
**Semester:** Fall 2026


## Project Overview

This project investigates whether historical hospital encounter data
can be used to predict hospital readmission within 30 days.

The project compares Logistic Regression and Decision Tree models,
evaluates predictive performance and demographic subgroup differences,
and develops an interactive Gradio simulator to explore follow-up
selection strategies.

This is an educational, retrospective analysis and is not intended
for clinical decision-making.

## Project Demonstration

Watch our video demonstration of the Hospital
Readmission Risk Prediction project, including
the interactive decision-support dashboard.

[Watch the Demo on YouTube](https://youtu.be/VTLoUsycH8A)

## Dataset

Source: UCI Diabetes 130-US Hospitals (1999–2008)

Original dataset:
- 101,766 hospital encounters
- 50 original variables

After excluding encounters with discharge codes indicating death:
- 100,114 eligible encounters
- 44 baseline predictors

Target variable:
- 1: Readmission within 30 days
- 0: Otherwise

The dataset is stored in the data folder with its accompanying
IDS_mapping.csv file.

## Project Structure

Hospital_Readmission_Project10/
    README.md
    notebooks/
        Project10_Hospital_Readmission_Setup.ipynb
    data/
        diabetic_data.csv
        IDS_mapping.csv
    figures/
        Saved analysis and evaluation figures
    models/
        final_logistic_regression.joblib
    dashboard/
        simulator_test_data.csv
    reports/
        Final report and supporting documentation

## Software Requirements

Python: 3.13.18
pandas: 2.2.3
numpy: 2.4.6
scikit-learn: 1.6.1
matplotlib: 3.10.0
seaborn: 0.13.2
gradio: 6.31.0
joblib: 1.6.0

## How to Run

1. Open Project10_Hospital_Readmission_Setup.ipynb in Google Colab.
2. Mount Google Drive.
3. Confirm that PROJECT_DIR points to the correct project folder.
4. Install the required Python libraries.
5. Run the notebook cells sequentially.
6. Review the generated tables and figures.
7. Launch the Gradio dashboard to explore the simulations.

The notebook expects the original CSV files inside the data folder.

## Modeling Methods

Two classification models were developed:

1. Logistic Regression
2. Decision Tree

The data was separated into training, validation, and test sets
using patient-aware group splitting to avoid patient overlap.

Numerical features were imputed using the median and standardized.
Categorical features were imputed using the most frequent value
and transformed using one-hot encoding.

Logistic Regression was selected using validation performance.

## Final Test Results

Selected model: Logistic Regression

- Test encounters: 14,998
- Readmission prevalence: 11.35%
- AUROC: 0.6556
- Average Precision: 0.2153
- Brier Score: 0.0968

These results indicate modest predictive discrimination.

## Additional Evaluation

The project includes:

- ROC and Precision-Recall curves
- Probability calibration analysis
- Precision and recall at different risk thresholds
- Follow-up capacity analysis
- Demographic subgroup evaluation
- Patient-level bootstrap confidence intervals
- Decision curve analysis
- Logistic Regression coefficient analysis
- Permutation feature importance
- Prediction-time sensitivity analysis

## Prediction-Time Sensitivity Analysis

Five potentially timing-sensitive predictors were excluded
from an alternative 39-feature Logistic Regression model.

Validation results:

Original model:
- AUROC: 0.6602
- Average Precision: 0.2194
- Brier Score: 0.0979

Sensitivity model:
- AUROC: 0.6279
- Average Precision: 0.2029
- Brier Score: 0.0987

This analysis assessed dependence on selected predictors but
did not establish that all remaining features were leakage-free.

## Interactive Dashboard

The Gradio application contains two simulations:

1. Risk Threshold Simulator
2. Follow-Up Capacity Simulator

The dashboard displays:

- Flagged or selected encounters
- Observed readmissions captured
- Precision
- Recall

The simulations use retrospective test data and do not
estimate prevented readmissions.

Gradio links generated in Colab are temporary.

## Limitations

The dataset contains historical encounters from 1999–2008.
The model has modest predictive performance, and results may
not generalize to modern hospitals or different populations.

Subgroup performance differences were observed across gender,
race, and age categories.

The availability of all predictors at hospital discharge could
not be independently verified.

The project is intended for research and education only,
not clinical deployment.
