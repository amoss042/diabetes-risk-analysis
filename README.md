# Diabetes Risk Analysis and Prediction Using Health and Lifestyle Factors

## Project Overview

This project investigates whether health, lifestyle, and demographic factors can be used to identify patterns associated with diabetes-related status and predict the target variable.

The project combines data cleaning, exploratory data analysis, statistical analysis, supervised machine learning, hyperparameter tuning, comparative model evaluation, and integrated predictor importance analysis.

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

**data/raw/**

Original dataset.

**data/processed/**

Cleaned dataset used throughout the project.

**notebooks/01_data_cleaning.ipynb**

Data inspection, cleaning, and preprocessing preparation.

**notebooks/02_eda.ipynb**

Exploratory data analysis and visualizations.

**notebooks/03_statistical_analysis.ipynb**

Statistical summaries, hypothesis tests, and association measures.

**notebooks/04_logistic_regression.ipynb**

Logistic Regression baseline and class-weighting experiments.

**notebooks/05_decision_tree.ipynb**

Decision Tree experiments and hyperparameter tuning.

**notebooks/06_random_forest.ipynb**

Random Forest experiments and hyperparameter tuning.

**notebooks/07_final_model_comparison.ipynb**

Final model comparison and evaluation.

**notebooks/08_final_visualizations.ipynb**

Final exploratory visualizations, statistical association analysis, midterm versus final model comparison, hyperparameter tuning evaluation, comparative confusion matrices, aggregated feature importance, and integrated predictor rankings.

**results/**

Saved predictions, evaluation metrics, confusion matrices, feature importance, statistical summaries, and integrated predictor rankings.

**figures/**

Saved exploratory graphs, model evaluation figures, and final comparative visualizations.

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

Additional hyperparameter tuning experiments were conducted for Decision Tree and Random Forest models. Original and tuned configurations were compared to evaluate changes in predictive performance.

Evaluation metrics included accuracy, precision, recall, F1-score, ROC-AUC, and confusion matrices.

## Final Machine-Learning Results

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7290 | 0.3101 | 0.7718 | 0.4425 | 0.8214 |
| Decision Tree | 0.7099 | 0.2909 | 0.7526 | 0.4196 | 0.8023 |
| Random Forest | 0.7350 | 0.3134 | 0.7571 | 0.4433 | 0.8209 |
| Tuned Decision Tree | 0.6981 | 0.2830 | 0.7611 | 0.4126 | 0.7996 |
| Tuned Random Forest | 0.7492 | 0.3231 | 0.7308 | 0.4481 | 0.8215 |

The tuned Random Forest achieved the highest accuracy, precision, and F1-score among the five evaluated configurations.

Logistic Regression achieved the highest recall, while its ROC-AUC was nearly identical to that of the tuned Random Forest.

Hyperparameter tuning improved Random Forest F1-score but did not improve Decision Tree F1-score.

The class-weighted configurations improved minority-class detection but increased false-positive predictions.

## Midterm Versus Final Model Comparison

The original Logistic Regression model achieved high overall accuracy but demonstrated limited ability to identify positive diabetes-related cases.

The final Logistic Regression model substantially improved minority-class detection.

| Metric | Midterm | Final |
|---|---:|---:|
| Accuracy | 86.34% | 72.90% |
| Precision | 53.38% | 31.01% |
| Recall | 15.32% | 77.18% |
| F1-score | 23.81% | 44.25% |
| ROC-AUC | 82.09% | 82.14% |

These results demonstrate the importance of evaluating multiple performance metrics when working with imbalanced classification datasets.

## Feature Importance and Integrated Predictor Analysis

Logistic Regression coefficients were extracted to examine the direction and magnitude of predictive associations.

Decision Tree and Random Forest feature importance scores were calculated to identify predictors contributing to the models' decisions.

Encoded features were aggregated into their original predictor categories to facilitate interpretation and comparison across models.

An integrated ranking was developed using four analytical approaches:

- Absolute Pearson correlation with the target variable
- Logistic Regression coefficient magnitude
- Decision Tree feature importance rankings
- Random Forest feature importance rankings

Original and tuned configurations were combined within their respective tree-based model families before calculating the overall consensus ranking.

The highest-ranked predictors were:

| Predictor | Average Rank |
|---|---:|
| High Blood Pressure | 2.00 |
| General Health | 2.00 |
| BMI | 4.25 |
| High Cholesterol | 5.12 |
| Age | 5.38 |

These findings demonstrate consistency across multiple statistical and machine-learning approaches.

Feature importance indicates predictive relationships and does not establish causation.

## Final Visualizations

Eleven additional high-resolution figures were developed to support the final report and presentation, including:

- Health factor comparisons
- Pearson correlation heatmap
- Target correlation analysis
- Cramér's V association analysis
- Comparative model performance
- Midterm versus final Logistic Regression comparison
- Hyperparameter tuning comparison
- Comparative confusion matrices
- Encoded feature importance
- Aggregated original predictor importance
- Integrated predictor ranking heatmap

All eleven final figures were exported at 300 DPI and are available in the figures/ directory.

Supporting statistical summaries and predictor rankings are available in the results/ directory.

## How to Run the Project

1. Install Python and VS Code with the Jupyter extension.
2. Clone or download the repository.
3. Open the project folder in VS Code.
4. Install the required packages from the project root:

   `pip install -r requirements.txt`

5. Open the notebooks/ folder.
6. Run the notebooks in numerical order, starting with 01_data_cleaning.ipynb and ending with 08_final_visualizations.ipynb.

The notebooks use relative file paths and should be executed with notebooks/ as the working directory.

The final visualization notebook can also be executed independently when the cleaned dataset and previously generated model-result CSV files are available in their corresponding repository directories.

Notebook 08 was independently tested using the repository's existing dataset and model-result files, and all code cells executed successfully.

## Limitations

The dataset contains self-reported survey data from 2015.

The binary target combines diabetes and prediabetes into a single positive class.

The dataset is imbalanced, which affects the tradeoff between precision and recall.

The cross-sectional nature of the dataset limits conclusions regarding temporal relationships and causality.

Feature importance methods differ across algorithms, and the integrated ranking provides a comparative summary rather than a formal measure of causal influence.

The models identify predictive associations rather than causal relationships and are not intended for clinical diagnosis.

## Team Responsibilities

**Member 1:** Data cleaning, preprocessing, machine-learning models, feature importance, and code organization.

**Member 2:** Statistical analysis and model evaluation.

**Member 3:** Exploratory data analysis, final visualizations, comparative model performance interpretation, midterm versus final evaluation, hyperparameter tuning interpretation, comparative confusion matrix analysis, aggregated feature importance, integrated predictor rankings, and final visualization notebook development.
