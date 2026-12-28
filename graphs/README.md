# COPD Data Visualizations

This section presents visualizations and key
findings from the COPD Healthcare Data Analysis
project.

## 1. Average Smoking Pack-Years by COPD Severity

![Smoking Exposure](01_smoking_copd_severity.png)

### Key Findings

- Average smoking exposure was higher in the
  moderate and severe COPD groups.
- The very severe group demonstrated lower
  average smoking exposure.
- Smoking pack-years did not show a consistent
  increase across COPD severity categories.

### Clinical Interpretation

Other factors may contribute to COPD severity.
Further statistical analysis is required to
determine the significance of these differences.

---

## 2. Mean FEV1 by COPD Severity

![Mean FEV1](02_fev1_copd_severity.png)

### Key Findings

- Mean FEV1 progressively decreases across COPD severity categories.
- The mild group has the highest mean FEV1.
- The very severe group has the lowest mean FEV1.

### Clinical Interpretation

Lower FEV1 reflects greater airflow limitation. The observed pattern is consistent with spirometric COPD severity grading, which is based on FEV1 percent predicted.

---

## 3. Distribution of FEV1 Percent Predicted

![FEV1 Predicted Distribution](03_fev1_predicted_distribution.png)

### Key Findings

- The analysis included 101 observations.
- Mean FEV1 percent predicted was 58.53%.
- Median FEV1 percent predicted was 60%.
- Standard deviation was 22.29 percentage points.
- The middle 50% of observations ranged from 42% to 75%.
- The interquartile range was 33 percentage points.
- Values ranged from 3.29% to 102%.
- No outliers were identified using the 1.5 IQR criterion.

### Clinical Interpretation

The distribution demonstrates substantial variability in pulmonary function across the COPD study population. The median FEV1 percent predicted falls within the moderate spirometric airflow limitation range.

The extremely low minimum value of 3.29% warrants verification against the original dataset.

---

## 4. FEV1 Percent Predicted After Provisional Correction

![Corrected FEV1 Distribution](04_fev1pred_corrected_distribution.png)

### Key Findings

- The analysis included 101 observations.
- Mean FEV1 percent predicted increased from 58.53% to 59.48%.
- The median remained approximately 60%.
- The middle 50% of observations ranged from approximately 43% to 75%.
- No statistical outliers were identified using the 1.5 IQR criterion.
- The distribution appears relatively balanced.

### Clinical Interpretation

Pulmonary function demonstrates substantial variability across the COPD study population. The median remains within the moderate spirometric airflow limitation range.

### Data Quality Considerations

Two values were provisionally corrected. These corrections still require verification against the original source records.

## 5. Comorbidity Distribution in COPD Records

![Comorbidity Distribution](05_comorbidity_distribution.png)

### Key Findings

- Diabetes was the most frequently recorded comorbidity (20.79%).
- Atrial fibrillation was recorded in 19.80% of records.
- Muscular conditions were recorded in 18.81% of records.
- Hypertension was recorded in 11.88% of records.
- Ischemic heart disease was the least frequently recorded of the five comorbidities (8.91%).

### Clinical Interpretation

The distribution highlights the presence of metabolic, cardiovascular, and muscular comorbidities in the COPD study population. These conditions may contribute to disease burden and functional limitations.

### Data Quality Considerations

- Multiple comorbidities may coexist within the same record.
- These findings represent record-level frequencies rather than unique-patient prevalence.
- Interpretation assumes that 1 indicates the presence of a comorbidity, pending confirmation from the dataset documentation.

---

## 6. Age Distribution of COPD Records

![Age Distribution](06_age_distribution.png)

### Key Findings

- The analysis included 101 observations.
- The mean age was 70.1 years.
- The median age was 71 years.
- The standard deviation was 7.9 years.
- Ages ranged from 44 to 88 years.
- The middle 50% of observations ranged from
  65 to 75 years.
- The interquartile range was 10 years.
- The distribution was unimodal and moderately
  negatively skewed (skewness = -0.72).

### Clinical Interpretation

Older adults were predominantly represented
in this COPD dataset. Age is an important
variable when evaluating pulmonary function,
exercise capacity, and functional limitations.

### Data Considerations

The age distribution describes the study
sample and may not be representative of
the general COPD population.

---

## 7. COPD Records by Age Group

![Age Group Distribution](07_age_group_distribution.png)

### Key Findings

- The analysis included 101 records.
- The 70–79 age group had the highest frequency, with 49 records (48.51%).
- The 60–69 age group accounted for 33 records (32.67%).
- Individuals aged 60–79 accounted for 81.19% of all records.
- Individuals aged 80 and older accounted for 9.90%.
- The under-50 age group was the least represented (1.98%).

### Clinical Interpretation

The dataset predominantly represents older adults. Age is an important factor when evaluating pulmonary function, exercise capacity, comorbidities, and functional limitations.

### Data Considerations

These findings represent record-level frequencies rather than population-level COPD prevalence. The limited representation of younger individuals may affect the generalizability of the analytical findings.

---

## 8. Distribution of COPD Severity

![COPD Severity Distribution](08_copd_severity_distribution.png)

### Key Findings

- The analysis included 101 COPD records.
- Moderate COPD was the most frequently recorded
  severity category, with 43 records (42.57%).
- Severe COPD accounted for 27 records (26.73%).
- Mild COPD accounted for 23 records (22.77%).
- Very severe COPD accounted for 8 records (7.92%).
- Moderate and severe COPD combined accounted
  for 69.31% of all records.
- Severe and very severe COPD combined accounted
  for 34.65% of all records.

### Clinical Interpretation

Moderate COPD was the predominant severity category.
The substantial representation of severe and very
severe COPD highlights the importance of evaluating
pulmonary function, symptom burden, and exercise
capacity across severity categories.

### Data Considerations

These findings represent record-level severity
distributions rather than unique-patient prevalence
because repeated patient IDs were retained in
the dataset.

---

## 9. Relationship Between Age and COPD Severity

![Age by COPD Severity](09_age_by_copd_severity.png)

### Key Findings

- The analysis included 101 COPD records.
- Mild COPD had a median age of 70 years.
- Moderate COPD had a median age of 72 years.
- Severe COPD had a median age of 72 years.
- Very severe COPD had a median age of 68 years.
- Age distributions showed substantial overlap
  across all severity categories.
- The very severe category demonstrated greater
  interquartile variability.
- Potential outliers were observed in the mild
  and severe categories.

### Clinical Interpretation

Increasing age did not show a consistent
relationship with increasing COPD severity
within this dataset. Statistical testing is
required to determine whether age differences
across severity categories are significant.

### Data Considerations

The small sample size of the very severe
category (8 records) and unresolved repeated
patient IDs limit the interpretation and
generalizability of these findings.

---

## 10. Overall Distribution of Smoking History

![Smoking History Distribution](10_smoking_history_distribution.png)

### Key Findings

- Mean smoking exposure was 39.70 pack-years.
- Median smoking exposure was 36 pack-years.
- Standard deviation was 24.56 pack-years.
- Smoking exposure ranged from 1 to 109 pack-years.
- The middle 50% of records ranged from
  20 to 54 pack-years.
- The interquartile range was 34 pack-years.
- The distribution was positively skewed.
- Relatively few records exceeded 80 pack-years.

### Clinical Interpretation

The distribution demonstrates substantial
variability in cumulative smoking exposure.
Smoking history is an important clinical
variable when evaluating COPD severity,
pulmonary function, and exercise capacity.

### Data Quality Considerations

Extreme smoking history values require
verification against the original dataset
documentation and should not be automatically
excluded.

These findings describe record-level smoking
exposure rather than unique-patient prevalence.

---

## 11. Relationship Between Smoking History and COPD Severity

![Smoking History by COPD Severity](11_smoking_history_by_severity.png)

### Key Findings

- Severe COPD had the highest mean smoking exposure (44.07 pack-years), followed by moderate COPD (42.24 pack-years).
- Moderate and severe COPD had identical median smoking exposure of 38 pack-years.
- Severe COPD demonstrated the greatest variability in smoking history.
- Very severe COPD had the lowest mean and median smoking exposure.
- Potential upper outliers were observed in the mild and moderate COPD categories.
- No consistent increasing trend in cumulative smoking exposure was observed across all severity categories.

### Limitations

- The very severe COPD category contained only eight records.
- Unresolved repeated patient IDs may affect the independence of observations.
- Extreme PackHistory values require source verification.
- These findings represent record-level observations and do not establish causation.

### Conclusion

Cumulative smoking exposure did not demonstrate a consistent increasing pattern across COPD severity categories in this dataset. Further investigation using validated patient-level data and adjustment for potential confounding factors is recommended.

---

## 12. Relationship Between FEV1PRED and COPD Severity

![FEV1 Percent Predicted by COPD Severity](12_fev1pred_by_copd_severity.png)

### Key Findings

- FEV1 percent predicted decreased progressively across increasing COPD severity categories.
- Mean FEV1PRED values were:
  - Mild: 85.09%
  - Moderate: 64.64%
  - Severe: 39.97%
  - Very severe: 24.00%
- Potential lower outliers were observed in the mild and very severe categories.
- Some records classified as mild COPD had unexpectedly low FEV1PRED values, suggesting potential classification inconsistencies.

### Clinical Interpretation

The decreasing pattern is consistent with worsening airflow obstruction. If FEV1PRED was used to define COPD severity, this relationship is expected and does not represent an independent association.

### Limitations

- Provisionally corrected FEV1PRED values require source verification.
- Unresolved repeated patient IDs may affect the independence of observations.
- The very severe COPD category contained only eight records.
- Potential severity classification inconsistencies require further investigation.

### Conclusion

FEV1 percent predicted decreased progressively across COPD severity categories, consistent with worsening airflow obstruction. However, data quality concerns and potential classification inconsistencies limit interpretation.

---

## 13–14. Relationship Between FEV1, FVC and COPD Severity

### FEV1 by COPD Severity

![FEV1 by COPD Severity](13_fev1_by_copd_severity.png)

### FVC by COPD Severity

![FVC by COPD Severity](14_fvc_by_copd_severity.png)

### Key Findings

- Both FEV1 and FVC demonstrated a progressive decreasing trend across increasing COPD severity categories.
- Mean FEV1 decreased from 2.37 L in mild COPD to 0.64 L in very severe COPD.
- Mean FVC decreased from 3.77 L in mild COPD to 1.82 L in very severe COPD.
- The mild COPD category demonstrated the greatest interquartile variability in FEV1.
- A potential upper outlier was observed in FEV1 within the severe category.
- A potential lower outlier was observed in FVC within the very severe category.

### Clinical Interpretation

These findings are consistent with worsening pulmonary function across increasing COPD severity categories. However, if spirometry measurements were used to define severity, the observed relationships are not entirely independent.

### Limitations

- Previously identified pulmonary function inconsistencies require source verification.
- Unresolved repeated patient IDs may affect the independence of observations.
- The very severe COPD category contained only eight records.
- Potential outliers require verification before exclusion.
- Absolute lung volumes may be influenced by age, sex, and height.

## Conclusion

Both FEV1 and FVC decreased progressively across COPD severity categories, consistent with worsening pulmonary function. Data quality concerns and potential confounding factors should be considered when interpreting these findings.


---

## 15–17. Overall Distribution of Pulmonary Function Measurements

### Distribution of FEV1

![FEV1 Distribution](15_fev1_distribution.png)

### Distribution of FVC

![FVC Distribution](16_fvc_distribution.png)

### Distribution of FEV1 Percent Predicted

![FEV1 Percent Predicted Distribution](17_fev1pred_distribution.png)

### Key Findings

- FEV1 demonstrated a slightly right-skewed distribution, with the highest concentration of records between approximately 1.0 and 2.1 liters.
- FEV1 ranged from 0.45 to 3.18 liters, with a mean and median of 1.60 liters.
- FVC demonstrated a positively skewed distribution, with the highest concentration of records around 2.0–2.4 liters.
- FVC ranged from 1.14 to 5.37 liters, with a mean of 2.95 liters and a median of 2.77 liters.
- FEV1PRED demonstrated an approximately symmetric distribution centered around 60%, with values ranging from 14% to 102%.
- All three measurements contained 101 non-missing records.

### Clinical Interpretation

The distributions demonstrate considerable variability in pulmonary function across the dataset. These measurements provide important clinical information for evaluating airflow obstruction and respiratory impairment.

### Limitations

- Previously identified pulmonary function inconsistencies require source verification.
- Provisionally corrected FEV1PRED values may influence the distribution.
- Unresolved repeated patient IDs may affect the independence of observations.
- Distribution shapes were assessed visually.

### Conclusion

The distributions demonstrate substantial variability in pulmonary function measurements. Further source validation is recommended before drawing definitive clinical conclusions.

---

## 18. Distribution of FEV1/FVC Ratio

![FEV1/FVC Ratio Distribution](18_fev1_fvc_ratio_distribution.png)

### Key Findings

- A total of 101 records were analyzed.
- The mean FEV1/FVC ratio was 53.87%.
- The median ratio was 55.26%.
- The standard deviation was 13.24 percentage points.
- Ratios ranged from 24.76% to 84.86%.
- 91 records (90.10%) fell below the 70% clinical threshold.
- 10 records (9.90%) had ratios at or above 70%.

### Clinical Interpretation

The majority of records demonstrated reduced FEV1/FVC ratios, consistent with an obstructive spirometric pattern.

### Limitations

- Pre- or post-bronchodilator measurement status requires confirmation.
- Records at or above 70% require further source verification.
- Unresolved repeated patient IDs may affect the independence of observations.

### Conclusion

The distribution demonstrates a high prevalence of reduced FEV1/FVC ratios within the dataset. Further clinical and source validation is recommended before drawing definitive diagnostic conclusions.

---

## 19. FEV1/FVC Ratio by COPD Severity

![FEV1/FVC Ratio by COPD Severity](19_fev1_fvc_ratio_by_severity.png)

### Key Findings

- FEV1/FVC ratios progressively decreased with increasing COPD severity.
- Mean FEV1/FVC ratios by severity:
  - Mild: 64.19%
  - Moderate: 56.83%
  - Severe: 45.72%
  - Very severe: 35.81%
- Ten records (9.90%) had ratios at or above the 70% diagnostic threshold, including five mild and five moderate COPD records.
- All severe and very severe COPD records had ratios below 70%.
- Potential lower outliers were observed in the mild and moderate categories.

### Clinical Interpretation

The decreasing FEV1/FVC ratios across COPD severity categories are consistent with increasing airflow obstruction.

The red dashed line represents the 70% post-bronchodilator diagnostic threshold for COPD.

### Limitations

- Bronchodilator measurement status is unknown.
- Previously identified pulmonary function inconsistencies require further verification.
- Unresolved repeated patient IDs may affect the independence of observations.
- The very severe category contains only eight records.
- Records with ratios at or above 70% require further verification rather than automatic exclusion.

### Conclusion

The analysis demonstrates a descriptive inverse relationship between FEV1/FVC ratio and COPD severity. Further clinical and source validation is recommended before drawing definitive conclusions.

---

## 20. Walking Distance by COPD Severity

![Walking Distance by COPD Severity](20_walking_distance_by_severity.png)

### Key Findings

- A total of 100 records with available walking distance measurements were analyzed.
- Median walking distance progressively decreased with increasing COPD severity:
  - Mild: 459 meters
  - Moderate: 419.5 meters
  - Severe: 375 meters
  - Very severe: 289 meters
- Median walking distance was 170 meters lower in very severe COPD compared with mild COPD.
- The severe category demonstrated the greatest variability (SD = 118.43 meters).
- Potential lower outliers were observed in the mild and moderate categories.
- Potential upper outliers were observed in the severe and very severe categories.

### Clinical Interpretation

Greater COPD severity is associated with reduced functional exercise capacity.

### Data Quality

- One record (0.99%) had a missing MWT1Best measurement.
- No missing COPD severity values were identified.
- The analysis included 100 of 101 records (99.01%).
- The missing record was excluded from this analysis only and retained in the cleaned dataset.

### Limitations

- Unequal group sizes.
- Small sample size in the very severe category (8 records).
- Unresolved repeated patient IDs.
- Potential confounding factors.

### Conclusion

The boxplot demonstrates an inverse descriptive association between COPD severity and walking distance without establishing causality or statistical significance.

---

## 21. Mean Walking Distance by COPD Severity

![Mean Walking Distance by COPD Severity](21_mean_walking_distance_by_severity.png)

### Key Findings

| COPD Severity | Records | Mean Distance (m) | SD (m) |
|---|---:|---:|---:|
| Mild | 23 | 458.09 | 74.24 |
| Moderate | 42 | 407.12 | 98.53 |
| Severe | 27 | 368.67 | 118.43 |
| Very Severe | 8 | 290.88 | 75.73 |

- Mean walking distance progressively decreased with increasing COPD severity.
- Mean walking distance was 167.21 meters lower in very severe COPD compared with mild COPD, representing a 36.5% reduction.
- The severe category demonstrated the greatest variability.
- Error bars represent mean plus or minus one standard deviation.

### Clinical Interpretation

The findings suggest an inverse association between COPD severity and functional exercise capacity.

### Limitations

- Unequal group sizes and small sample sizes.
- One missing walking distance measurement.
- Unresolved repeated patient IDs.
- Potential confounding factors.
- Error bars represent variability rather than confidence intervals or statistical significance.

### Conclusion

The bar chart complements the boxplot by demonstrating progressively lower mean walking distances across increasing COPD severity categories. Further statistical analysis is required to establish statistical significance.

---

## 22. Relationship Between Lung Function and Walking Distance

![Lung Function vs. Walking Distance](22_lung_function_vs_walking_distance.png)

### Key Findings

| Statistical Measure | Result |
|---|---:|
| Sample size | 100 |
| Pearson correlation (r) | 0.423 |
| P-value | 0.000012 |
| R-squared | 0.179 |
| Explained variability | 17.9% |
| Unexplained variability | 82.1% |

- A moderate positive linear association was observed between FEV1 percent predicted and walking distance.
- The association was statistically significant under standard Pearson test assumptions.
- Higher FEV1 percent predicted values were generally associated with greater walking distances.
- Considerable dispersion around the regression line suggests that lung function alone does not fully explain exercise capacity.
- A potential outlier was observed at approximately 45% FEV1 predicted and 699 meters of walking distance.

### Clinical Interpretation

Better pulmonary function is associated with greater functional exercise capacity. Other clinical and physiological factors may also influence walking performance.

### Limitations

- One missing walking distance measurement.
- Unresolved repeated patient IDs.
- Provisionally corrected FEV1PRED values.
- Potential outliers and unmeasured confounding factors.
- Repeated patient IDs may violate the independence assumption and affect the validity of the p-value.

### Conclusion

FEV1 percent predicted demonstrates a moderate positive association with walking distance, accounting for approximately 17.9% of its observed variability. The association does not establish causality.

## 23. Distribution of Walking Test Measurements

![Distribution of Walking Test Measurements](23_walking_test_distributions.png)

### Key Findings

| Measurement | Mean (m) | Median (m) | SD (m) |
|---|---:|---:|---:|
| MWT1 | 385.86 | 419 | 104.74 |
| MWT2 | 390.28 | 399 | 107.75 |
| MWT1Best | 399.16 | 420 | 106.63 |

- All three distributions showed a concentration of walking distances around 400–500 meters.
- Walking distances demonstrated considerable variability.
- Potential extreme observations were identified at both lower and higher walking distances.
- MWT1Best demonstrated a higher mean walking distance than either individual walking test.

### Clinical Interpretation

The distributions demonstrate substantial differences in functional exercise capacity across COPD records.

### Limitations

- Two missing MWT1 measurements.
- One missing MWT2 measurement.
- One missing MWT1Best measurement.
- Unresolved repeated patient IDs.
- Potential outliers.

### Conclusion

The walking test distributions demonstrate considerable variability in functional exercise capacity. Further analysis is required to identify factors associated with these differences.

## 24. Distribution of Symptom Scores

![Distribution of Symptom Scores](24_symptom_score_distributions.png)

### Key Findings

| Measurement | Records | Mean | Median | SD | Skewness |
|---|---:|---:|---:|---:|---:|
| CAT | 100 | 17.65 | 18.00 | 7.88 | -0.103 |
| HAD | 100 | 10.73 | 9.50 | 7.34 | 0.677 |
| SGRQ | 101 | 40.19 | 38.21 | 18.24 | 0.189 |

- CAT scores ranged from 3 to 32.
- HAD scores ranged from 0 to 30.
- SGRQ scores ranged from 2 to 77.44.
- CAT scores were approximately symmetric.
- HAD scores demonstrated moderate positive skewness, with observations concentrated toward lower scores.
- SGRQ scores were approximately symmetric with slight positive skewness.

### Clinical Interpretation

The distributions demonstrate variability in COPD symptom burden, psychological distress, and respiratory health-related quality of life.

### Limitations

- One CAT measurement was unavailable.
- One HAD measurement was unavailable.
- Unresolved repeated patient IDs.
- Potential measurement inconsistencies.
- Skewness alone does not establish normality.

### Conclusion

CAT, HAD, and SGRQ scores demonstrate heterogeneous health outcomes across COPD records. Further analysis is required to evaluate their relationships with disease severity and functional exercise capacity.

## 25. Mean Symptom Scores by COPD Severity

![Mean Symptom Scores by COPD Severity](25_mean_symptom_scores_by_severity.png)

### Key Findings

| COPD Severity | Mean CAT | Mean HAD | Mean SGRQ |
|---|---:|---:|---:|
| Mild | 15.68 | 8.27 | 32.51 |
| Moderate | 15.21 | 10.12 | 37.48 |
| Severe | 21.44 | 12.15 | 48.85 |
| Very Severe | 23.38 | 16.00 | 47.58 |

- CAT scores were higher in severe and very severe COPD, reaching the highest mean of 23.38.
- HAD scores increased progressively from 8.27 in mild COPD to 16.00 in very severe COPD.
- SGRQ scores generally increased with COPD severity, reaching the highest mean of 48.85 in the severe group.
- CAT and SGRQ scores did not increase uniformly across all severity categories.
- The very severe group demonstrated the highest mean CAT and HAD scores.

### Clinical Interpretation

Advanced COPD severity was generally associated with greater symptom burden, increased psychological distress, and poorer respiratory health-related quality of life.

### Limitations

- Unequal group sizes.
- Small sample size in the very severe group (n = 8).
- One unavailable CAT measurement.
- One unavailable HAD measurement.
- Unresolved repeated patient IDs.
- Potential confounding factors.
- Mean scores do not capture within-group variability.
- Statistical significance has not been established.

### Conclusion

Mean CAT, HAD, and SGRQ scores suggest an association between advanced COPD severity and poorer patient-reported health outcomes. Further statistical analysis is required to establish the significance of these differences.

## 26. Symptom Score Boxplots by COPD Severity

![Symptom Score Boxplots by COPD Severity](26_symptom_score_boxplots_by_severity.png)

### Key Findings

- CAT median scores were higher in severe and very severe COPD groups.
- HAD median scores increased progressively across all four severity categories.
- Several upper outliers were observed in HAD scores.
- SGRQ median scores were highest in the severe COPD group.
- Score distributions overlapped across severity categories, indicating individual variability in symptom burden.
- The boxplots demonstrate differences in median scores, interquartile ranges, and score variability.

### Clinical Interpretation

Advanced COPD severity was generally associated with greater symptom burden, psychological distress, and poorer respiratory health-related quality of life.

### Limitations

- Unequal group sizes.
- Small sample size in the very severe group (n = 8).
- Unavailable CAT and HAD measurements.
- Unresolved repeated patient IDs.
- Potential confounding factors.
- Potential outliers.
- Observed differences are descriptive and do not establish statistical significance.

### Conclusion

The boxplots complement the mean score analysis by demonstrating differences in central tendency, variability, and distribution across COPD severity categories. Further statistical testing is required to establish the significance of these differences.

## 27. Spearman Correlation Between Symptom Scores, Lung Function, and Walking Distance

![Spearman Correlation Heatmap](27_symptom_score_correlation_heatmap.png)

### Key Findings

| Symptom Score | FEV1 | FEV1PRED | FVC | MWT1Best |
|---|---:|---:|---:|---:|
| CAT | -0.300 | -0.330 | -0.245 | -0.441 |
| HAD | -0.225 | -0.251 | -0.133 | -0.336 |
| SGRQ | -0.318 | -0.371 | -0.219 | -0.510 |

- All 12 Spearman correlation coefficients were negative.
- SGRQ demonstrated the strongest observed negative correlation with walking distance (ρ = -0.510).
- CAT demonstrated a moderate negative correlation with walking distance (ρ = -0.441).
- HAD demonstrated a negative correlation with walking distance (ρ = -0.336).
- FEV1PRED demonstrated stronger negative correlations with all three symptom scores than FEV1 or FVC.
- FVC demonstrated the weakest correlations with symptom scores.

### Clinical Interpretation

Higher COPD symptom burden, psychological distress, and poorer respiratory health-related quality of life were associated with reduced lung function and functional exercise capacity.

Walking distance demonstrated stronger correlations with symptom scores than the pulmonary function measurements examined.

### Limitations

- Missing measurements.
- Unresolved repeated patient IDs.
- Potential measurement inconsistencies.
- Potential confounding factors.
- Statistical significance cannot be established from correlation coefficients alone.
- Correlation does not establish causality.

### Conclusion

Functional exercise capacity demonstrated the strongest negative correlations with all three symptom scores among the clinical measurements examined. SGRQ showed the strongest observed relationship with walking distance. Further statistical analysis is required to evaluate independent associations and statistical significance.

## 28. Spearman Correlation Bar Chart

![Spearman Correlation Bar Chart](28_spearman_correlation_bar_chart.png)

### Key Findings

- All symptom scores demonstrated negative correlations with lung function and walking distance.
- MWT1Best demonstrated the strongest negative correlations with all three symptom scores.
- SGRQ showed the strongest overall negative correlation with walking distance (ρ = -0.510).
- CAT demonstrated a moderate negative correlation with walking distance (ρ = -0.441).
- HAD showed consistently weaker correlations than CAT and SGRQ.
- FVC demonstrated the weakest correlations with all three symptom scores.

### Clinical Interpretation

Higher symptom burden, psychological distress, and poorer respiratory health-related quality of life were associated with reduced lung function and functional exercise capacity.

The bar chart complements the correlation heatmap by facilitating comparison of the direction and magnitude of correlations across clinical measurements.

### Limitations

- Missing measurements.
- Unresolved repeated patient IDs.
- Potential measurement inconsistencies.
- Potential confounding factors.
- Statistical significance has not been established by this visualization.
- Correlation does not establish causality.

### Conclusion

Walking distance demonstrated stronger negative correlations with symptom scores than the pulmonary function measurements examined. These findings highlight the potential importance of functional exercise capacity in assessing COPD-related health outcomes.

## 29. Spearman Correlation of Clinical Variables

![Clinical Correlation Heatmap](29_clinical_correlation_heatmap.png)

### Key Findings

| Variable Pair | Spearman Correlation |
|---|---:|
| FEV1 and FEV1PRED | 0.85 |
| FEV1 and FVC | 0.82 |
| CAT and SGRQ | 0.72 |
| FEV1PRED and FEV1/FVC Ratio | 0.71 |
| HAD and SGRQ | 0.56 |
| CAT and HAD | 0.54 |
| FEV1 and Walking Distance | 0.45 |
| FVC and Walking Distance | 0.45 |
| FEV1PRED and Walking Distance | 0.41 |
| SGRQ and Walking Distance | -0.51 |
| CAT and Walking Distance | -0.44 |
| HAD and Walking Distance | -0.34 |
| Age and Walking Distance | -0.27 |
| Smoking History and Walking Distance | -0.24 |

- Strong positive correlations were observed among pulmonary function measurements.
- CAT, HAD, and SGRQ demonstrated positive correlations with one another.
- Walking distance was positively correlated with pulmonary function measurements.
- All three symptom scores were negatively correlated with walking distance.
- SGRQ demonstrated the strongest negative correlation with walking distance.
- Age and smoking history demonstrated weak negative correlations with walking distance.
- Strong correlations among pulmonary function variables suggest potential multicollinearity.

### Clinical Interpretation

Better pulmonary function was associated with greater functional exercise capacity.

Higher symptom burden, psychological distress, and poorer respiratory health-related quality of life were associated with reduced walking distance.

The correlations among pulmonary function variables highlight the importance of assessing multicollinearity before developing multivariable regression models.

### Limitations

- Missing measurements.
- Unresolved repeated patient IDs.
- Potential measurement inconsistencies.
- Potential confounding factors.
- Statistical significance cannot be established from correlation coefficients alone.
- Correlation does not establish causality.
- Potential multicollinearity requires further assessment.

### Conclusion

The comprehensive Spearman correlation analysis identifies relationships among demographic characteristics, smoking history, pulmonary function, symptom burden, and functional exercise capacity.

These findings provide a foundation for multivariable regression analysis and further investigation of factors associated with COPD-related health outcomes.

## 30. Spearman Correlation Heatmap Using Corrected FEV1PRED

![Corrected Spearman Correlation Heatmap](30_corrected_spearman_correlation_heatmap.png)

### Key Findings

| Variable Pair | Spearman Correlation |
|---|---:|
| CAT and SGRQ | 0.718 |
| HAD and SGRQ | 0.555 |
| CAT and HAD | 0.545 |
| FEV1 and Walking Distance | 0.455 |
| SGRQ and Walking Distance | -0.510 |
| Smoking History and Walking Distance | -0.238 |
| Corrected FEV1PRED and Walking Distance | 0.02 |
| FEV1 and Corrected FEV1PRED | 0.05 |
| Corrected FEV1PRED and CAT | -0.06 |
| Corrected FEV1PRED and HAD | -0.03 |
| Corrected FEV1PRED and SGRQ | -0.10 |

- CAT and SGRQ demonstrated the strongest positive correlation.
- SGRQ demonstrated the strongest negative correlation with walking distance.
- FEV1 demonstrated a moderate positive correlation with walking distance.
- Smoking history demonstrated a weak negative correlation with walking distance.
- Corrected FEV1PRED demonstrated weak or negligible correlations with the clinical variables examined.
- The correlation between FEV1 and FEV1PRED decreased from 0.85 using the original variable to 0.05 using the corrected variable.
- This substantial difference warrants further validation of the correction method.

### Clinical Interpretation

Greater symptom burden and poorer respiratory health-related quality of life were associated with reduced functional exercise capacity.

The substantial differences between original and corrected FEV1PRED correlations highlight the importance of data validation and measurement consistency before clinical interpretation.

### Limitations

- Missing measurements.
- Unresolved repeated patient IDs.
- Potential measurement inconsistencies.
- Potential confounding factors.
- The FEV1PRED correction method requires further verification.
- Correlation does not establish causality.
- Statistical significance cannot be established from correlation coefficients alone.

### Conclusion

The corrected Spearman correlation analysis demonstrates relationships among pulmonary function, symptom burden, smoking history, and functional exercise capacity.

Further validation of corrected FEV1PRED and assessment of statistical uncertainty using 95% cluster bootstrap confidence intervals are warranted.

## 31. Cluster Bootstrap Confidence Intervals

![Cluster Bootstrap Confidence Intervals](31_cluster_bootstrap_confidence_intervals.png)

### Key Findings

- All seven selected correlations completed 5,000 valid bootstrap iterations.
- CAT and SGRQ demonstrated the strongest positive association (ρ = 0.718, 95% CI [0.579, 0.822]).
- Walking distance and SGRQ demonstrated the strongest negative association (ρ = -0.510, 95% CI [-0.648, -0.344]).
- Smoking history and walking distance demonstrated the weakest association (ρ = -0.238, 95% CI [-0.423, -0.035]).
- All seven individual 95% confidence intervals excluded zero.
- CAT and SGRQ had the narrowest confidence interval, indicating greater precision.
- Smoking history and walking distance had the widest confidence interval, indicating greater uncertainty.

### Clinical Interpretation

Higher symptom burden and poorer respiratory health-related quality of life were associated with reduced functional exercise capacity.

Cluster bootstrapping was used to account for potential dependence among repeated patient observations.

### Limitations

- Relatively small patient sample.
- Repeated patient IDs were assumed to represent the same patients.
- Missing paired observations were excluded.
- Correlations were selected after exploratory data analysis.
- Confidence intervals were not adjusted for multiple comparisons.
- Correlation does not establish causality.

### Conclusion

Cluster bootstrap analysis provided additional statistical support for the selected correlations while quantifying their uncertainty. These exploratory findings require further validation.

## 32. Sensitivity Analysis Comparison

![Sensitivity Analysis Comparison](32_sensitivity_analysis_comparison.png)

### Key Findings

- All seven selected Spearman correlations retained their original positive or negative direction across the three analytical scenarios.
- CAT and SGRQ consistently demonstrated the strongest positive association.
- Walking distance and SGRQ consistently demonstrated the strongest negative association.
- Smoking history and walking distance demonstrated the weakest association.
- Outlier exclusion generally reduced correlation magnitudes slightly.
- Patient-level aggregation resulted in minimal changes compared with baseline correlations.
- Similar bar lengths across the three scenarios support the relative robustness of the selected correlations.

### Clinical Interpretation

The observed relationships among symptom burden, pulmonary function, respiratory health-related quality of life, and functional exercise capacity remained relatively consistent across the analytical scenarios.

### Limitations

- Relatively small patient sample.
- Unresolved repeated patient IDs.
- Missing measurements.
- Potential confounding factors.
- Results may depend on the outlier exclusion criteria and patient-level aggregation method.
- Sensitivity analysis does not establish causality or statistical significance.

### Conclusion

Neither outlier exclusion nor patient-level aggregation substantially altered the observed correlation patterns. These findings support the relative robustness of the selected clinical associations under the sensitivity analyses performed. Further validation is recommended.

## 33. Effect Size Analysis – Welch-Based Cohen's f

![Welch-Based Cohen's f](33_effect_size_cohens_f.png)

### Key Findings

- FEV1 demonstrated a large effect size
  (Cohen's f = 1.5755) across COPD severity groups.
- This indicates substantial differences in
  pulmonary function across severity categories.

## 34. Effect Size Analysis – Rank-Based Eta Squared

![Rank-Based Eta Squared](34_effect_size_rank_eta_squared.png)

### Key Findings

- FEV1 percent predicted: 0.8162 (large).
- FVC: 0.3178 (large).
- Walking distance (MWT1Best): 0.1599 (large).
- HAD score: 0.0343 (small).
- Smoking history: 0.0000 (negligible estimated effect).

## 35. Effect Size Analysis – Eta Squared

![Eta Squared](35_effect_size_eta_squared.png)

### Key Findings

- FVC percent predicted: 0.4247 (large).
- FEV1/FVC ratio: 0.4197 (large).
- CAT score: 0.1555 (large).
- SGRQ score: 0.1149 (medium).

### Clinical Interpretation

Pulmonary function, exercise capacity, and symptom
burden demonstrated substantial differences across
COPD severity groups.

### Limitations

- Large pulmonary function effect sizes may be
  partly expected because of severity classification.
- Different effect size measures should not be
  directly compared.
- Effect size classifications are conventional
  guidelines, not definitive clinical thresholds.
- Effect sizes do not establish causality or
  statistical significance.

### Conclusion

Pulmonary function variables demonstrated large
effect sizes across COPD severity groups, while
functional exercise capacity, symptom burden,
and respiratory quality of life also showed
meaningful group differences.

## 36. Residuals vs. Fitted Values

![Residuals vs. Fitted Values](36_residuals_vs_fitted.png)

### Key Findings

- Residuals were generally scattered around the
  horizontal zero-reference line.
- No obvious systematic curved pattern was observed,
  providing preliminary support for linearity.
- No distinct funnel-shaped pattern was identified,
  although residual spread varied across fitted values.
- Several large positive and negative residuals
  suggested potential outliers.

### Statistical Interpretation

The residual plot provides preliminary support
for linearity but does not establish
homoscedasticity.

### Limitations

Visual inspection alone cannot confirm regression
assumptions. Additional statistical assessment
is necessary.

### Conclusion

Cluster-robust standard errors were used to
account for potential within-patient dependence
and heteroscedasticity.

## 37. Q-Q Plot of Regression Residuals

![Q-Q Plot of Regression Residuals](37_qq_plot_residuals.png)

### Key Findings

- Most residual quantiles closely followed the diagonal reference line.
- The central portion of the distribution demonstrated good agreement with the theoretical normal distribution.
- Minor deviations in the upper tail suggested possible mild positive skewness.
- No substantial departures from normality were apparent in the visible portion of the plot.

### Statistical Interpretation

The Q-Q plot provides preliminary visual support for approximate normality of the regression residuals.

### Limitations

- Visual inspection alone cannot establish normality.
- Tail deviations may indicate departures from the theoretical normal distribution.
- Potential within-patient dependence should be considered when interpreting statistical normality tests.

### Conclusion

The regression residuals appear approximately normally distributed, with minor deviations in the upper tail. The Shapiro-Wilk test provides a supplementary assessment of residual normality.

## 38. Cook's Distance – Influential Observations

![Cook's Distance](38_cooks_distance.png)

### Key Findings

- The regression analysis included 98 observations.
- The Cook's distance threshold (4/n) was 0.0408.
- Most observations had Cook's distance values below the threshold.
- Several observations exceeded the threshold, indicating potentially influential observations.
- The maximum Cook's distance was approximately 0.06.
- No observations had a Cook's distance exceeding 1.

### Statistical Interpretation

Cook's distance measures the potential influence of individual observations on the estimated regression coefficients.

Observations exceeding the threshold warrant further investigation but do not necessarily indicate data errors or require removal.

### Limitations

- The 4/n threshold is a screening guideline rather than a definitive exclusion criterion.
- Cook's distance alone cannot establish whether an observation should be removed.
- Potential within-patient dependence should be considered.

## 39. Regression Coefficient Comparison Across Three Models

![Regression Coefficient Comparison](39_regression_coefficient_comparison.png)

### Key Findings

- All six predictors maintained the same direction of association across the three regression models.
- FEV1 demonstrated a consistent positive association with exercise capacity.
- Age and smoking exposure demonstrated consistent negative associations with exercise capacity.
- CAT and HAD remained statistically insignificant across all three models.
- SGRQ demonstrated sensitivity to the exclusion of potentially influential observations.
- Age, PackHistory, and FEV1 remained statistically significant across all three analytical approaches.

### Clinical Interpretation

Better pulmonary function was associated with greater walking distance, whereas older age and increased cumulative smoking exposure were associated with reduced exercise capacity.

### Limitations

- Regression coefficients are unstandardized.
- Differences in measurement units prevent direct comparison of relative predictor importance.
- The graph does not display confidence intervals or statistical significance.
- Observational associations do not establish causality.

### Conclusion

The comparison supports the relative robustness of the associations between age, smoking exposure, pulmonary function, and exercise capacity across the three regression models.
### Conclusion


Most observations demonstrated limited individual influence on the regression model. Several potentially influential observations were identified, supporting further investigation and sensitivity analysis to evaluate model robustness.

## 40. Standardized Regression Coefficients

![Standardized Regression Coefficients](40_standardized_regression_coefficients.png)

### Key Findings

- SGRQ demonstrated the largest negative standardized association with exercise capacity.
- Age demonstrated the second-largest negative standardized association.
- FEV1 was the only predictor with a positive standardized association.
- PackHistory demonstrated a smaller negative standardized association than age and SGRQ.
- CAT and HAD demonstrated smaller negative associations that were not statistically significant.

### Statistical Interpretation

Standardized regression coefficients allow comparison of the relative magnitude and direction of adjusted associations across predictors measured in different units.

### Clinical Interpretation

Poorer respiratory health-related quality of life, older age, and greater cumulative smoking exposure were associated with reduced exercise capacity, while better pulmonary function was associated with greater exercise capacity.

### Limitations

- Standardized coefficients are dependent on the characteristics of the study sample.
- The graph does not display confidence intervals or p-values.
- Coefficient magnitude alone does not establish statistical significance or predictor importance.
- Observational associations do not establish causality.

### Conclusion

Age, FEV1, and PackHistory demonstrated consistent statistically significant associations across all three regression models.

Although SGRQ demonstrated the largest absolute standardized coefficient, its statistical significance was sensitive to the exclusion of potentially influential observations.

## 41. Forest Plot of Regression Coefficients

![Forest Plot](41_forest_plot_regression.png)

### Key Findings

- AGE demonstrated a statistically significant negative association with walking distance (95% CI: -5.91 to -1.97).
- PackHistory demonstrated a statistically significant negative association (95% CI: -1.50 to -0.24).
- FEV1 demonstrated a statistically significant positive association (95% CI: 17.90 to 62.42).
- CAT and HAD confidence intervals crossed zero, indicating statistically nonsignificant associations.
- SGRQ demonstrated a statistically significant negative association (95% CI: -3.55 to -0.56).

### Statistical Interpretation

The forest plot illustrates the direction, magnitude, and statistical uncertainty of adjusted regression coefficients.

Confidence intervals that exclude zero indicate statistical significance at the 5% level.

### Clinical Interpretation

Older age, greater cumulative smoking exposure, and poorer respiratory health-related quality of life were associated with reduced exercise capacity.

Better pulmonary function was associated with greater walking distance.

### Limitations

- Regression coefficients are unstandardized.
- SGRQ lost statistical significance in the sensitivity analysis.
- Statistical significance does not establish clinical importance.
- Observational associations do not establish causality.

### Conclusion

AGE, PackHistory, and FEV1 demonstrated consistent statistically significant associations across all three regression models.

SGRQ was statistically significant in the original model but demonstrated reduced robustness in the sensitivity analysis.

## 42. Training vs. Testing R² Across Five Folds

![Cross-Validation Performance](42_cross_validation_r2.png)

### Key Findings

- Training R² remained relatively consistent across the five folds, ranging from 0.483 to 0.572.
- Testing R² demonstrated greater variability, ranging from 0.206 to 0.536.
- Folds 2 and 5 demonstrated the largest differences between training and testing performance.
- Fold 3 demonstrated the highest testing R².
- Fold 4 demonstrated nearly identical training and testing R² values.
- All five folds demonstrated positive testing R² values.

### Statistical Interpretation

R² measures the proportion of variability in the outcome explained by the regression model relative to a mean-based baseline.

Differences between training and testing R² suggest potential overfitting or variability in patient characteristics across folds.

### Clinical Interpretation

The model demonstrated predictive ability for exercise capacity in COPD patients, although performance varied across validation folds.

### Limitations

- The relatively small dataset may contribute to variability across folds.
- Internal cross-validation does not establish external generalizability.
- Differences between training and testing performance do not definitively establish overfitting.
- R² alone does not establish clinical predictive utility.

### Conclusion

The regression model demonstrated positive predictive performance across all five validation folds, although variability in testing performance suggests limitations in generalizability.

Further validation using a larger, independent COPD dataset is recommended before clinical predictive application.

## 43. Residuals vs. Fitted Values with LOWESS Smoothing

![Visual Assessment of Linearity](43_residuals_lowess_linearity.png)

### Key Findings

- Residuals were distributed on both sides of the zero-reference line.
- The LOWESS smoothing line demonstrated mild curvature.
- A downward trend was observed at higher fitted walking distances.
- The pattern suggests potential departures from linearity and systematic overprediction at higher fitted values.
- No prominent funnel-shaped pattern was observed, consistent with the previously reported nonsignificant Breusch-Pagan test.

### Statistical Interpretation

LOWESS (Locally Weighted Scatterplot Smoothing) helps identify nonlinear patterns in regression residuals.

A relatively horizontal smoothing line around zero supports the linearity assumption, whereas systematic curvature suggests potential model misspecification.

### Clinical Interpretation

The regression model may overestimate walking distance among COPD patients with higher predicted exercise capacity.

### Limitations

- Visual assessment of linearity is subjective.
- LOWESS curvature does not definitively establish nonlinearity.
- The relatively small sample size may affect the smoothing pattern.
- A nonsignificant Breusch-Pagan test does not establish constant residual variance.
- Potential within-patient dependence should be considered.

### Conclusion

The linearity assumption appears approximately satisfied across the central range of fitted values. However, potential nonlinear relationships at the extremes should be acknowledged as a model limitation.

Further assessment of nonlinear relationships may improve model specification.




