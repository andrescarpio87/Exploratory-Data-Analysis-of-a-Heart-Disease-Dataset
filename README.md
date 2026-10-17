# Exploratory Data Analysis and Machine Learning for Heart Disease Prediction

**Biomedical Engineering | Python | Data Science | Machine Learning**

## Project Overview

This project combines Exploratory Data Analysis (EDA) and Machine Learning to investigate patterns associated with heart disease using clinical data.

The analysis focuses on understanding the relationships between cardiovascular variables and the presence of heart disease, followed by the development and evaluation of a binary classification model.

The project was developed using Python and Jupyter Notebook, applying data preprocessing, statistical exploration, visualization, logistic regression, and cross-validation.

## Objectives

- Explore clinical variables associated with heart disease.
- Identify relevant patterns through statistical analysis and data visualization.
- Prepare clinical data for binary classification.
- Develop a Logistic Regression model for heart disease prediction.
- Evaluate model performance using accuracy, recall, and a confusion matrix.
- Assess model stability through stratified cross-validation.

## Dataset

The project uses the **UCI Heart Disease dataset**, containing 920 observations and 16 original columns.

The dataset includes demographic and clinical information from multiple medical centers, including Cleveland, Hungary, Switzerland, and VA Long Beach.

The original target variable, `num`, was converted into a binary classification target:

- `0`: No heart disease.
- `1`: Presence of heart disease.

### Selected Predictive Features

| Feature | Description |
|---|---|
| `age` | Patient age |
| `sex` | Patient sex |
| `thalch` | Maximum heart rate achieved |
| `oldpeak` | Exercise-induced ST depression |

These four features were selected for the predictive modeling stage.

## Technologies and Libraries

- **Python:** Data processing and machine learning development.
- **Pandas:** Data manipulation and exploratory analysis.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualizations.
- **Scikit-learn:** Data preprocessing, classification, and model evaluation.
- **Jupyter Notebook:** Interactive development and documentation.

## Methodology

### 1. Exploratory Data Analysis

The initial stage involved examining the dataset structure, exploring clinical variables, identifying missing values, and investigating relationships between selected features and heart disease outcomes.

Visualizations included histograms, boxplots, and scatter plots to support the interpretation of clinical patterns.

### 2. Data Preparation

The target variable was transformed into a binary classification outcome.

The dataset was divided into training and testing subsets using an 80/20 stratified split to preserve the proportion of positive and negative cases.

- Training observations: 736
- Testing observations: 184
- Random state: 42

Feature scaling was performed using `StandardScaler`, fitted on the training data and applied to the test data.

### 3. Machine Learning Model

A **Logistic Regression** classifier was trained using the four selected clinical features.

Logistic regression was chosen as an interpretable baseline approach for binary classification.

### 4. Model Evaluation

Model performance was evaluated using:

- Accuracy
- Recall
- Confusion matrix

Recall was prioritized because false negatives are particularly important in healthcare-related classification problems.

### 5. Cross-Validation

Five-fold Stratified K-Fold cross-validation was performed to evaluate model stability across different data partitions.

The cross-validation pipeline included median imputation, standardization, and logistic regression.

## Model Performance

### Test Set Results

| Metric | Result |
|---|---:|
| Accuracy | 77.17% |
| Recall | 83.33% |
| True Positives | 85 |
| True Negatives | 57 |
| False Positives | 25 |
| False Negatives | 17 |

The model correctly identified approximately 83% of the positive heart disease cases in the test set.

However, 17 positive cases were incorrectly classified as negative, highlighting the importance of further model improvement before considering any clinical application.

### Cross-Validation Results

| Metric | Result |
|---|---:|
| Cross-validation method | Stratified 5-Fold |
| Mean Recall | 81.54% |
| Recall Standard Deviation | 2.54 percentage points |

The cross-validation results suggest reasonably consistent recall performance across the evaluated partitions.

## Key Findings

The exploratory analysis identified differences in several clinical variables between individuals with and without heart disease, particularly age, maximum heart rate, and exercise-induced ST depression.

The logistic regression model demonstrated that a relatively small set of clinical variables can provide useful predictive information within this dataset.

The results also highlight the importance of evaluating false negatives and using appropriate validation techniques in healthcare-related machine learning.

## Limitations

This project is an educational and exploratory analysis.

The model was evaluated using a historical dataset and has not undergone external clinical validation.

Its predictions should not be used for medical diagnosis, screening decisions, or patient management.

Future improvements could include additional feature engineering, model comparison, hyperparameter optimization, and external validation.

## Project Notebook

The complete analysis, visualizations, preprocessing steps, model training, and evaluation results are available in the Jupyter Notebook included in this repository.

## Author

**Andrés Carpio Batista**

Biomedical Engineering Graduate

Python | Data Analysis | Machine Learning

Cartago, Costa Rica

[GitHub Profile](https://github.com/andrescarpio87)
