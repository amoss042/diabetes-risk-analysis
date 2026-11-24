
# Diabetes Risk Analysis and Prediction Using Health and Lifestyle Factors

## Project Overview

This project investigates whether health, lifestyle, and demographic factors can be used to identify patterns associated with diabetes-related status and predict the target variable.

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

No missing values were identified. Identical rows were retained because the dataset does not contain unique respondent identifiers, and different respondents may provide identical answers.

## Project Structure

data/raw/
Original dataset.

data/processed/
Cleaned dataset used throughout the project.

notebooks/01_data_cleaning.ipynb
Data inspection, cleaning, and preprocessing preparation.

notebooks/02_eda.ipynb
Exploratory data analysis and visualizations.

notebooks/03_statistical_analysis.ipynb
Statistical summaries, hypothesis tests, and association measures.

notebooks/04_logistic_regression.ipynb
Logistic Regression baseline and class-weighting experiments.

notebooks/05_decision_tree.ipynb
Decision Tree experiments.

notebooks/06_random_forest.ipynb
Random Forest experiments.

notebooks/07_final_model_comparison.ipynb
Final model comparison and evaluation.

results/
Saved predictions, evaluation metrics, confusion matrices, and feature importance.

figures/
Saved graphs and model evaluation figures.

## Machine-Learning Methodology

The dataset was divided into 80% development data and 20% testing data using a stratified split with random_state=42.

An additional validation split was created from the development data to compare model configurations.

Preprocessing included:
- StandardScaler for BMI, MentHlth, and PhysHlth
- OneHotEncoder for GenHlth, Age, Education, and Income
- No additional scaling for the remaining binary variables

Three supervised classification algorithms were evaluated:
1. Logistic Regression
2. Decision Tree
3. Random Forest

For each algorithm, unweighted and class-weighted configurations were compared using validation F1-score.

The selected configuration was retrained on the full development dataset and evaluated on the held-out test set.

Evaluation metrics included accuracy, precision, recall, F1-score, ROC-AUC, and confusion matrices.

## Final Machine-Learning Results

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7290 | 0.3101 | 0.7718 | 0.4425 | 0.8214 |
| Decision Tree | 0.7100 | 0.2909 | 0.7526 | 0.4196 | 0.8023 |
| Random Forest | 0.7350 | 0.3134 | 0.7571 | 0.4433 | 0.8209 |

Random Forest achieved the highest F1-score, while Logistic Regression achieved the highest recall and ROC-AUC.

The class-weighted configurations improved minority-class detection but increased false-positive predictions.

## Feature Importance

Logistic Regression coefficients were extracted to examine the direction and magnitude of predictive associations.

Decision Tree and Random Forest feature importance scores were calculated to identify predictors contributing to the models' decisions.

The resulting tables and figures are available in the results/ and figures/ folders.

Feature importance indicates predictive relationships and does not establish causation.

## How to Run the Project

1. Install Python and VS Code with the Jupyter extension.
2. Open the project folder in VS Code.
3. Install the required packages:

   pip install -r requirements.txt

4. Open the notebooks/ folder.
5. Run the notebooks in numerical order, starting with 01_data_cleaning.ipynb.

The notebooks use relative file paths and should be executed with notebooks/ as the working directory.

## Limitations

The dataset contains self-reported survey data from 2015.

The binary target combines diabetes and prediabetes into a single positive class.

The dataset is imbalanced, which affects the tradeoff between precision and recall.

The models identify predictive associations rather than causal relationships and are not intended for clinical diagnosis.

## Team Responsibilities

Member 1: Data cleaning, preprocessing, machine-learning models, feature importance, and code organization.

Member 2: Statistical analysis and model evaluation.

Member 3: Exploratory data analysis, visualizations, and interpretation.
