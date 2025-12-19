# Data_Analysis_Group10_FinalProject
Heart Disease Diagnostic Analysis: An Exploratory Data Analysis (EDA) of 270 clinical records to identify key predictors of cardiovascular risk using Python, Pandas, and Matplotlib.

# Heart Disease Diagnostic Analysis 🩺

## Project Overview
This project provides an in-depth Exploratory Data Analysis (EDA) of a heart disease dataset containing 270 clinical observations. The objective is to analyze how demographic factors (age, gender) and clinical metrics (cholesterol, blood pressure, heart rate) correlate with the presence of heart disease.

## Dataset Features
The dataset includes 13 clinical features and 1 target variable:
- **Demographics**: Age, Sex.
- **Clinical Measurements**: Chest Pain Type, Resting BP, Cholesterol, Fasting Blood Sugar, Resting ECG.
- **Stress Test Metrics**: Max Heart Rate achieved, Exercise-induced Angina, ST Depression (Oldpeak), ST Slope.
- **Target**: Presence or Absence of Heart Disease.

## Key Statistical Insights
Based on the descriptive statistics of the cohort:
- **Average Age**: 54.43 years.
- **Cholesterol Variation**: Mean of 249.6 mg/dl with a **Standard Deviation of 51.68**, indicating high variability among patients.
- **Peak Performance**: The **median Maximum Heart Rate (Max HR)** is 153.5 bpm.

## Analysis Results
### 1. Gender Disparity
Our analysis reveals a significant prevalence of heart disease in males within this dataset.
* **Males**: 83.3% of confirmed cases.
* **Females**: 16.7% of confirmed cases.

### 2. Age-Related Risk
Cardiovascular risk shows a sharp increase with age:
* **50-60 years**: Highest risk group (45.8% of cases).
* **>60 years**: High risk group (32.5% of cases).
* **<40 years**: Low prevalence (5% of cases).

## Visualizations
The analysis includes various visualizations to support these findings:
- Pie charts for gender and age group distribution among diseased patients.
- Correlation analysis of clinical biomarkers.

## Technologies Used
- **Python 3.13
- **Pandas**: Data manipulation and cleaning.
- **Matplotlib/Seaborn**: Data visualization.

## How to Run
1. Clone the repository: `git clone https://github.com/your-username/heart-disease-analysis.git`
2. Install dependencies: `pip install pandas matplotlib numpy`
3. Run the analysis Jupyter notebook.
