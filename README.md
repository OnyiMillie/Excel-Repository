## This project performed a comprehensive Excel-based analysis of the Kaggle diabetes dataset. The goal was to examine BMI patterns, demographic risks, lifestyle factors, glycaemic profiles, cardiometabolic comorbidities, and time trends using structured worksheets and PivotTables.

Research Questions 1: What clinical, demographic, and lifestyle characteristics differentiate individuals with diabetes from those without diabetes?
Sheets used: BMI_CATEGORY, bmi, SMOKING_COUNT, hb1Ac-category, diabetes_dataset
This research question integrates:
•	BMI & Diabetes Profile: Distribution across BMI categories (Normal, Overweight, Obese, Underweight) and proportion diabetic.
•	Lifestyle Risk Factors: Smoking category distribution and how smoking levels compare between diabetic and non-diabetic groups.
•	Glycaemic Control: Proportion of individuals falling into Normal / Prediabetes / Diabetes HbA1c categories.
•	Clinical Indicators: Comparison of HbA1c and blood glucose patterns from the original sheet.


2. How does diabetes prevalence vary across demographic subgroups, including age, gender, and race?
Sheets used: AGE_GROUP, GENDER, race_diabetes, race_hypertension, race_hrt_disease, gender_hbp
This question integrates:
•	Age-specific prevalence: Pivot analyses showing diabetes counts in each age band (0–29, 30–49, 50-64, 65, +).
•	Gender patterns: PivotTables comparing diabetes counts among males and females.
•	Race-specific cardiometabolic burden:
o	Diabetes distribution across race groups
o	Hypertension distribution by race
o	Heart disease distribution by race
o	Gender-specific hypertension burden (gender_hbp)


3. How have diabetes prevalence and racial composition trends changed over time (2015–2022)?
Sheets used: time_series, time series_races
This question integrates:
•	Yearly diabetes trends: Average diabetes indicator per year (2015–2022).
•	Race composition by year: Year-to-year distribution of AfricanAmerican, Asian, Caucasian, Hispanic, and Other groups among individuals with diabetes.
•	Combined race–time patterns: Whether any race group becomes more or less represented in later years.

Process
•	Imported the Kaggle dataset into Excel (diabetes_dataset).
•	Created helper categories (age groups, BMI categories, HbA1c groups).
•	Built PivotTables in dedicated sheets for BMI distribution, age groups, gender, smoking history, race profiles, and yearly trends.
•	Created charts for BMI distribution, HbA1c categories, gender differences, race-specific disease burden, and time-trend analysis.
•	Compared diabetic vs non-diabetic groups using averages, proportions, and PivotTable breakdowns.

Project Insights
•	Clinical: Diabetic individuals have higher average BMI, HbA1c, and blood glucose values.
•	Lifestyle: Smoking history varies widely, with “never smokers” forming the largest group, but certain smoking categories show higher diabetes proportions.
•	Demographic: Diabetes prevalence increases substantially with age and is slightly higher in females. Race distribution is relatively balanced across all groups for diabetes, hypertension, and heart disease.
•	Time Trends: Average diabetes prevalence shows moderate year-to-year fluctuation with gradual increases in later years; racial compositions remain evenly distributed over time.

Conclusion
This Excel analysis integrates clinical, demographic, lifestyle, and temporal perspectives to provide a multi-dimensional understanding of diabetes patterns in the Kaggle dataset. Through PivotTables and Excel-based visualisations, the project demonstrates how large epidemiological datasets can be analysed effectively without programming tools. It also establishes a strong foundation for advanced modelling in Python, R, or Power BI.

Raw dataset link before analysis: https://storage.googleapis.com/kaggle-data-sets/5420190/8998172/bundle/archive.zip?X-Goog-Algorithm=GOOG4-RSA-SHA256&X-Goog-Credential=gcp-kaggle-com%40kaggle-161607.iam.gserviceaccount.com%2F20251227%2Fauto%2Fstorage%2Fgoog4_request&X-Goog-Date=20251227T085133Z&X-Goog-Expires=259200&X-Goog-SignedHeaders=host&X-Goog-Signature=baf52a946a685b69d991c9de0fcde2bc7dae993d1d2a7b87f4b7b89fef7b7f027ff2697015e53bffa0c4a5cb859770f4291686b835e08c8f4c429384fa0eb6710160da58abc2bf890feba3d9735f3678987fdcecbffdfaa62a3693e2321616504d58f1fcc2e732095fb75be75a0e0f3a65c5229243654024637d62949da75cad0b018ecb5ccf8c2ad5b585ab4cb143d8fdca7d0f9be2862907ad3e76d3f0ab1781e1ced3e337c50152b21f525760d71f7f0a6d4b1db786d1d54faaf0310156eef772cd7304f845824995a523bdc5e0e475a1feda32b343d121448c7997a1cb55665e52d7cf1d2ad2d9f47910f14c41071111d4a76c38c47b4462b8e38f702347
