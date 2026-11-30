
# Diabetes Risk Analysis and Prediction Using Health and Lifestyle Factors

## Project Overview

This project investigates whether health, lifestyle, and demographic factors can be used to identify patterns associated with diabetes-related status and classify individuals into two target categories.

The project combines data cleaning, exploratory data analysis, statistical analysis, and supervised machine learning.

## Research Question

Can health, lifestyle, and demographic factors be used to identify patterns associated with diabetes and predict diabetes-related status?

## Dataset

The project uses the CDC Diabetes Health Indicators dataset derived from the 2015 Behavioral Risk Factor Surveillance System (BRFSS).

Dataset source:
https://archive.ics.uci.edu/dataset/891/cdc+diabetes+health+indicators

The dataset contains:

- 253,680 observations
- 21 predictor variables
- 1 binary target variable: Diabetes_binary

Target classes:

- Class 0: No diabetes or prediabetes
- Class 1: Diabetes or prediabetes

Class distribution:

- Class 0: 218,334 observations (86.07%)
- Class 1: 35,346 observations (13.93%)

## Data Cleaning

The dataset was inspected for missing values, duplicate observations, data types, unique values, and variable ranges.

No missing values were identified.

The 24,206 identical rows were retained because unique respondent identifiers were unavailable, and different participants may provide identical survey responses.

The cleaned dataset was saved for subsequent analysis.

## Exploratory Data Analysis

Exploratory analysis examined:

- Target class distribution
- BMI
- Age
- High blood pressure
- High cholesterol
- Physical activity
- General health
- Smoking history

Bar charts, boxplots, descriptive summaries, and prevalence comparisons were used to examine patterns associated with diabetes-related status.

## Statistical Analysis

The statistical analysis included:

- Descriptive statistics
- BMI group comparisons
- Welch's independent samples t-test
- Chi-square tests of independence
- Cramer's V effect sizes

The statistical analysis examined associations between diabetes-related status and selected health and lifestyle factors.

## Machine-Learning Methodology

The dataset was divided into 80% development data and 20% testing data using stratified sampling and random_state=42.

The development dataset was further divided into training and validation subsets.

The resulting proportions were approximately:

- Training: 64%
- Validation: 16%
- Testing: 20%

Preprocessing included:

- StandardScaler for BMI, MentHlth, and PhysHlth
- OneHotEncoder for GenHlth, Age, Education, and Income
- Passthrough for the remaining binary variables

Preprocessing was performed within machine-learning pipelines to prevent preprocessing leakage.

Three supervised classification algorithms were evaluated:

1. Logistic Regression
2. Decision Tree
3. Random Forest

Unweighted and class-weighted configurations were compared using validation F1-score.

Decision Tree and Random Forest underwent hyperparameter tuning using nine parameter combinations per algorithm.

The selected configurations were retrained on the full development dataset and evaluated on the held-out test set.

## Selected Model Configurations

| Model | Parameters |
|---|---|
| Logistic Regression | max_iter=1000, class_weight=balanced |
| Decision Tree | max_depth=15, min_samples_leaf=50, class_weight=balanced |
| Random Forest | n_estimators=100, max_depth=18, min_samples_leaf=10, class_weight=balanced |

All models used random_state=42.

## Evaluation Metrics

Model evaluation included:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion matrices
- ROC curves

F1-score was used for configuration selection because of the imbalanced target distribution.

## Final Machine-Learning Results

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7290 | 0.3101 | 0.7718 | 0.4425 | 0.821446 |
| Tuned Decision Tree | 0.6981 | 0.2830 | 0.7611 | 0.4126 | 0.799649 |
| Tuned Random Forest | 0.7492 | 0.3231 | 0.7308 | 0.4481 | 0.821450 |

Tuned Random Forest achieved the highest observed test F1-score, accuracy, and precision.

Logistic Regression achieved the highest recall.

Logistic Regression and Random Forest achieved nearly identical ROC-AUC scores.

## Hyperparameter Tuning Results

| Model | Original Validation F1 | Tuned Validation F1 | Original Test F1 | Tuned Test F1 |
|---|---:|---:|---:|---:|
| Decision Tree | 0.4209 | 0.4275 | 0.4196 | 0.4126 |
| Random Forest | 0.4439 | 0.4513 | 0.4433 | 0.4481 |

Random Forest tuning improved validation and test F1-score.

Decision Tree tuning improved validation F1-score but decreased test F1-score.

Final configurations were selected using validation performance rather than test performance.

## Feature Importance

Logistic Regression coefficients and tree-based feature importance scores were extracted.

High blood pressure, BMI, high cholesterol, and general health were among the important predictors.

These findings were consistent with the exploratory and statistical analyses.

Feature importance describes predictive relationships and does not establish causation.

## Project Structure

    diabetes-risk-analysis/
    ├── data/
    │   ├── raw/
    │   └── processed/
    ├── notebooks/
    │   ├── 01_data_cleaning.ipynb
    │   ├── 02_eda.ipynb
    │   ├── 03_statistical_analysis.ipynb
    │   ├── 04_logistic_regression.ipynb
    │   ├── 05_decision_tree.ipynb
    │   ├── 06_random_forest.ipynb
    │   └── 07_final_model_comparison.ipynb
    ├── results/
    ├── figures/
    ├── requirements.txt
    ├── .gitignore
    └── README.md

## How to Run the Project

1. Install Python and VS Code with the Jupyter extension.
2. Open the project folder in VS Code.
3. Install the required packages:

       pip install -r requirements.txt

4. Open the notebooks folder.
5. Run all seven notebooks in numerical order.
6. Review the generated results and figures.

The notebooks use relative file paths and should be executed with notebooks/ as the working directory.

## Limitations

- Self-reported survey data from 2015.
- Substantial target class imbalance.
- Combined diabetes and prediabetes target.
- Relatively low model precision.
- Potential overlap of identical observations across dataset splits.
- No external validation dataset.
- Complex survey sampling weights were not incorporated.
- Cross-sectional data cannot establish future disease onset.
- Statistical associations do not establish causation.

The models are intended for research and are not designed to provide clinical diagnoses.

## Team Contributions

Member 1: Alyaa Mossa

Data cleaning, preprocessing, machine-learning implementation, class-imbalance experiments, hyperparameter tuning, feature importance, and repository organization.

Member 2: Jennifer Padin

Descriptive statistics, hypothesis testing, effect-size analysis, model evaluation, and statistical interpretation.

Member 3: Natalia Bartmann

Exploratory data analysis, data visualization, interpretation of exploratory findings, and comparison of EDA and machine-learning findings.

All members contributed to the final discussion, report, and presentation.