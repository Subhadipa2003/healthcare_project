# Healthcare Patient & Hospital Analytics (Project 04)

**Dataset:** Diabetes 130-US Hospitals for Years 1999-2008 (UCI Machine Learning Repository)

## Overview
In this project, I analyzed hospital encounter records from 130 US hospitals (1999-2008) to understand patient demographics, common diagnoses, department workload, medication patterns, factors linked to longer hospital stays, utilization per patient vs. per encounter, high-risk patient groups, and statistical outliers.

After cleaning (`"?"` converted to `NaN`, dropping `weight` [96.86% missing], `payer_code` [39.56% missing], zero-variance `examide`/`citoglipton`, and 3 `Unknown/Invalid` gender rows), the final dataset has **101,763 encounters** across **71,515 unique patients**.

## Folder Structure
```text
Healthcare_Analytics/
├── data/
│   ├── diabetic_data.csv
│   └── IDS_mapping.csv
├── notebooks/
│   └── healthcare_analysis.ipynb
├── src/
│   ├── analysis.py
│   └── report_generator.py
├── visualizations/
│   ├── 01_utilization_by_age_gender.png
│   ├── 02_top_diagnoses.png
│   ├── 03_departments_and_treatments.png
│   ├── 04_length_of_stay_drivers.png
│   ├── 05_utilization_per_patient_vs_encounter.png
│   ├── 06_high_risk_segments.png
│   └── 07_outlier_analysis_boxplots.png
├── report/
│   └── Healthcare_Analytics_Report.pdf
└── README.md
```

## Tech Stack
- Python 3
- pandas, NumPy
- Matplotlib, Seaborn
- ReportLab (for generating the PDF report)
- Jupyter Notebook (`nbformat`, `nbconvert`)

## Summary of Key Findings
1. **Highest Utilization Groups:** Patients aged 60-90 make up 64.6% of all encounters, peaking in `[70-80)` (26,066 encounters, 25.6%). Average stay grows with age from 2.55 days (`[0-10)`) to 4.81 days (`[80-90)`), while 30-day readmission peaks in `[20-30)` (14.24%) and `[80-90)` (12.08%). Caucasian (74.8%) and AfricanAmerican (18.9%) patients account for 93.7% of visits; Female patients represent 53.8% of encounters.
2. **Most Common Conditions:** Circulatory conditions are #1 for both primary diagnosis (`30,436` encounters, 29.9%) and total coded mentions across `diag_1-3` (`92,621`, 30.5%), followed by Respiratory (14.2% primary), Digestive (9.3% primary), and Diabetes (8.6% primary; 12.8% of all coded mentions).
3. **Top Departments & Medications:** Excluding `Unknown` specialty (49.08% missing), InternalMedicine (`14,635`), Emergency/Trauma (`7,565`), Family/GeneralPractice (`7,440`), Cardiology (`5,351`), and Surgery-General (`3,099`) have the highest patient volume. 77.0% of stays include a diabetes medication; Insulin is used in 53.44% of encounters (`54,383`), followed by Metformin (19.64%), Glipizide (12.47%), and Glyburide (10.47%).
4. **Length of Stay Drivers:** `time_in_hospital` correlates most strongly with `num_medications` (*r* = 0.47) and `num_lab_procedures` (*r* = 0.32), followed by `number_diagnoses` (*r* = 0.22) and `num_procedures` (*r* = 0.19). Urgent admissions average 4.61 days vs. 4.32 for Elective, and transfers to Rehab/SNF (5.79d) or Long-Term Care (7.06d) stay longer than routine Home discharges (3.70d).
5. **Utilization per Patient vs. Encounter (No Cost Data):** The dataset does not contain dollar or billing amounts. Using utilization proxies: per-encounter averages are 4.40 hospital days, 43.10 lab procedures, 1.34 clinical procedures, 16.02 medications, and 0.64 prior inpatient visits. Across unique patients (`71,515`), cumulative means reach 6.26 hospital days, 61.32 labs, 1.91 procedures, and 22.80 medications.
6. **High-Risk Patient Segments:** Patients with 3+ visits in the dataset (`26,153` encounters) have a 23.21% 30-day readmission rate (vs. 11.16% overall), and those with `>=2` prior inpatient visits (`14,615` encounters) have a 21.40% rate. Older adults (70+) with 8+ diagnoses (`30,512` encounters) average 5.04 hospital days and 12.29% 30-day readmission.
7. **Outlier Records:** `15,017` encounters (14.76%) are IQR outliers on at least one numeric utilization variable, and `4,325` encounters (4.25%) exceed `|Z| > 3`. Those extreme `|Z| > 3` encounters have a 23.03% 30-day readmission rate (more than double the 10.63% non-outlier rate) and stay 8.00 days on average (vs. 4.24 days).

## Limitations
- Uses only de-identified, publicly available UCI data from 1999-2008.
- Contains no monetary cost or billing columns.
- `weight` (96.86% missing) and `payer_code` (39.56% missing) were dropped; `medical_specialty` is `"Unknown"` for 49.08% of visits.
- Findings show correlations/associations rather than clinical causation.

## How to Run
```bash
pip install pandas numpy matplotlib seaborn scipy nbformat nbconvert ipykernel reportlab
python src/analysis.py
python src/report_generator.py
python -m nbconvert --to notebook --execute --inplace notebooks/healthcare_analysis.ipynb
```
