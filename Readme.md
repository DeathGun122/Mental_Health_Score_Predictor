## Description
We are building a regression model to predict a student's `Mental_Health_Score`, a continuous target ranging roughly from 3 to 10. The goal is to learn how digital habits, lifestyle choices, and self-reported stress influence mental health.

### Dataset
We use `Student_Social_Media_And_Mental_Health_Impact.csv`, containing **5,000 students** across 13 columns:

- **Demographics:** `Age`, `Gender`, `Country`
- **Social Media Usage:** `Avg_Daily_Usage_Hours`, `Daily_Unlocks`, `Most_Used_Platform`
- **Lifestyle Factors:** `Study_Hours`, `Sleep_Hours_Per_Night`, `Physical_Activity_Hours`
- **Stress:** `Stress_Level`, expected to be a strong predictor

### Modelling Approach
We will preprocess categorical variables and missing values, scale numeric features as needed, and train regression models (e.g., linear regression, random forests, gradient boosting). Performance will be evaluated with RMSE and R² against a baseline. The deliverable is a trained predictor of mental health score from student habits and lifestyle data.

## Tech Stack
Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, FastAPI, Pydantic, HTML, CSS, JavaScript

## Project Steps
* Importing Libraries and Loading Dataset
* Data Overview and Basic Statistics
* Exploratory Data Analysis (EDA)
* Data cleaning
* Handling Missing and Null Values, Outliers and Skewed Data
* Feature Engineering
* Data preprocessing and pipelining with ColumnTransformer
* Log transformation and standard scaling of Numeric Features
* Ordinal and Nominal encoding of Categorical Features
* Splitting Data into Training and Testing Sets
* Building ML Pipelines to preprocess, train data and make predictions
* Making a base linear regression model to compare with random forest model
* Hyperparameter tuning of Random Forest using RandomizedSearchCV
* Model evaluation, comparison and saving
* Creating Model API as backend using FastAPI
* Validating Data using Pydantic
* Creating Frontend using HTML, CSS, JavaScript
* Deploying Model API and Frontend

## Project Duration
16.12.2026 - 19.12.2026
