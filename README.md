
# COPD Healthcare Data Analysis

## Project Overview
An independent healthcare data analytics portfolio project investigating clinical factors associated with exercise capacity in patients with Chronic Obstructive Pulmonary Disease (COPD).

This project combines clinical knowledge, Python programming, statistical analysis, and Agile project management using Jira.
## Project Notebook

[View the Complete COPD Healthcare Data Analysis Notebook](COPD_Healthcare_Data_Analysis.ipynb)

## Dataset Description

The original COPD dataset contains 101 observations and 24 columns, including demographic characteristics, smoking history, pulmonary function, disease severity, symptom scores, comorbidities, and walking distance.

The dataset was used for educational and healthcare data analytics portfolio purposes.

**Dataset Source:** [COPD Patients Dataset – Kaggle](https://www.kaggle.com/datasets/prakharrathi25/copd-student-dataset)

**Dataset Version:** 2

**License:** CC0: Public Domain (as listed on Kaggle).

**Dataset Size:** 101 patients and 24 variables.

### Data Privacy

The publicly available Kaggle dataset contains numerical patient identifiers, demographic characteristics, clinical measurements, and comorbidity indicators. No direct personal identifiers, such as patient names, addresses, or dates of birth, were identified during the column review. The data is used for educational and healthcare analytics portfolio purposes.

## Project Objectives
- Clean and validate clinical data.
- Explore relationships between clinical variables.
- Evaluate factors associated with walking distance.
- Develop and evaluate multiple linear regression models.
- Document project progress using Agile methodology.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Jupyter Notebook
- Jira
- GitHub

## Data Cleaning and Validation
- Missing value assessment
- Duplicate detection
- Clinical range validation
- Data consistency checks
- Outlier identification

## Statistical Analysis
- Descriptive statistics
- Exploratory data analysis
- Correlation analysis
- Multiple linear regression
- Effect size visualization
- Residual analysis
- Heteroscedasticity assessment
- Robust standard errors
- Influential observation assessment

## Data Visualization Gallery

The project includes 43 analytical visualizations with detailed statistical findings, clinical interpretations, limitations, and conclusions.

The visualizations cover:

- Clinical variable distributions
- COPD severity and symptom assessment
- Correlation analysis
- Effect size analysis
- Sensitivity analysis
- Regression diagnostics
- Standardized regression coefficients
- Forest plots with 95% confidence intervals
- Five-fold cross-validation
- LOWESS linearity assessment

[View All 43 Graphs and Detailed Findings](graphs/README.md)


## Key Findings
- AGE: Each additional year of age was associated with a 3.94-meter decrease in walking distance.
- PackHistory: Each additional pack-year was associated with a 0.87-meter decrease in walking distance.
- FEV1: Each additional liter was associated with a 40.16-meter increase in walking distance.
- SGRQ: Each additional point was associated with a 2.05-meter decrease in walking distance.
- CAT and HAD did not demonstrate statistically significant adjusted associations with exercise capacity.

These findings represent statistical associations, not causal relationships.

## Model Validation and Robustness

- Age, FEV1, and cumulative smoking exposure remained statistically significant across all three regression models.
- SGRQ demonstrated the largest absolute standardized regression coefficient, but its statistical significance was sensitive to the exclusion of potentially influential observations.
- Five-fold cross-validation demonstrated positive testing R² values across all five folds.
- Training R² ranged from 0.483 to 0.572.
- Testing R² ranged from 0.206 to 0.536.
- LOWESS residual analysis suggested possible departures from linearity at higher predicted walking distances.

## Study Limitations

- The relatively small dataset may limit generalizability.
- Observational associations do not establish causality.
- Potential within-patient dependence should be considered.
- Variability in cross-validation performance suggests limitations in predictive reliability.
- Potential nonlinear relationships require further investigation.
- External validation is necessary before clinical predictive application.

## Clinical Conclusion

Older age, greater cumulative smoking exposure, and poorer respiratory health-related quality of life were associated with reduced exercise capacity in the original regression model.

Better pulmonary function was associated with greater walking distance.

Age, FEV1, and smoking exposure demonstrated the most consistent statistical associations across the regression models.


## Agile Project Management
The project was organized using Jira to practice Agile project management, including:

- Product backlog management
- Sprint planning
- Task prioritization
- Acceptance criteria
- Task tracking
- Documentation of analytical findings
- Sprint progress monitoring

### Project Progress

- Three completed sprints
- 25 project tasks
- 24 completed tasks
- 96% task completion rate
- Relational database modeling planned for Sprint 4

### Jira Documentation

[View Jira Agile Project Management Portfolio](COPD_Jira_Portfolio.csv)

## Professional Background
This project integrates my medical education and clinical knowledge with healthcare data analytics and statistical modeling skills.

## Project Purpose
This independent portfolio project demonstrates practical skills relevant to healthcare data analyst and clinical data analyst positions.
