# Paisabazaar Credit Score Analysis and Classification

## Project Overview

This project focuses on analysing customer financial data to understand the factors influencing credit scores and building Machine Learning models to classify customers into three categories: **Good, Standard, and Poor**.

The project uses Python for data analysis, visualization, statistical hypothesis testing and predictive modelling.

## Objectives

- Analyse customer financial and credit-related information.
- Perform data cleaning and exploratory data analysis (EDA).
- Identify important factors associated with credit scores.
- Conduct statistical hypothesis testing.
- Build and compare Machine Learning classification models.
- Evaluate model performance on previously unseen customers.

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Google Colab

## Dataset Information

- Total records: 100,000
- Original features: 28
- Target variable: `Credit_Score`
- Prediction categories: Poor, Standard, Good

The dataset contains customer income, outstanding debt, payment history, credit utilization, loan information and other financial attributes.

*Dataset is not included in this repository. Please refer to the original dataset source and its usage permissions.*

## Project Workflow

### 1. Data Exploration
- Understand dataset structure.
- Examine data types and statistical summaries.
- Identify missing values and duplicate records.

### 2. Data Cleaning
- Remove duplicate records.
- Check invalid and negative values.
- Exclude personal identifiers from model training.

### 3. Exploratory Data Analysis
- Analyse credit score distribution.
- Study income and outstanding debt.
- Examine payment delays and credit history.
- Visualize relationships between financial features.

### 4. Hypothesis Testing
Three statistical hypotheses are tested:
- Outstanding debt differences between Good and Poor credit score groups.
- Payment delay differences across credit score groups.
- Association between occupation and credit score.

### 5. Feature Engineering
- Create Debt-to-Income ratio.
- Create EMI-to-Salary ratio.
- Generate loan-type indicators.
- Apply categorical encoding and numerical scaling.

### 6. Machine Learning Models

Three classification algorithms are compared:

1. Logistic Regression
2. Random Forest Classifier
3. HistGradientBoosting Classifier

### 7. Model Evaluation
- Accuracy
- Macro F1-score
- Classification report
- Confusion matrix
- Feature importance

The dataset is split by customer using grouped cross-validation to prevent the same customer from appearing in both training and testing data.

## Expected Business Applications

- Credit risk analysis.
- Customer financial behaviour analysis.
- Supporting loan assessment.
- Identifying customers who may require additional review.

## Key Takeaway

This project demonstrates how Python, statistical analysis and Machine Learning can be applied to financial data to understand credit behaviour and support credit risk assessment.

**Note:** Model results and final conclusions should be updated after executing the notebook.

## Author

**Vaibhavi Kulkarni**

GitHub: https://github.com/Vaibhavi282004
