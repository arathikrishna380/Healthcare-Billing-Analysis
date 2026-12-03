
# Healthcare Billing & Insurance Analysis

## Introduction & Objective
In this project, we will take `healthcare_dataset.csv` from initial inspection through data cleaning, statistical validation, exploratory analysis, and final dataset export so it is ready for billing and healthcare analytics. Specifically, we will standardize column names and text formatting, audit missing values and duplicate visits, validate admission and discharge dates, filter out invalid zero or negative billing records, check numerical columns for outliers, and export the cleaned dataset (`cleaned_healthcare_dataset.csv`) while documenting observations at every step.

## Project & Analysis Objectives

* **Data Quality & Reliability:** Standardize column names and text formatting, resolve duplicate visit records, verify chronological date order (`discharge_date >= date_of_admission`), filter out zero or negative billing entries (`billing_amount <= 0`), and confirm numerical distributions via IQR outlier checks.
* **Billing & Financial Analysis:** Analyze `billing_amount` distributions, central tendency, and variability across medical conditions, admission types, insurance providers, hospitals, and doctors to identify high-cost drivers and potential billing anomalies.
* **Clinical & Demographic Insights:** Explore how `age`, `gender`, `blood_type`, `medical_condition`, `medication`, and `test_results` relate to patient care and treatment patterns.
* **Operational & Length-of-Stay Patterns:** Derive length of stay from `date_of_admission` and `discharge_date` to evaluate hospital utilization, room assignments (`room_number`), and admission types (`admission_type`) across facilities and insurance plans.

## Description of the 15 Dataset Columns
* **`name`:** Patient's full name associated with the hospital record.
* **`age`:** Patient's age in years at the time of the record.
* **`gender`:** Patient's recorded gender (e.g., Male, Female).
* **`blood_type`:** Patient's blood group classification (e.g., A+, O-, AB+).
* **`medical_condition`:** Primary diagnosed health condition or reason for care (e.g., Cancer, Diabetes, Hypertension, Asthma, Obesity).
* **`date_of_admission`:** Date on which the patient was admitted to the facility.
* **`doctor`:** Attending or treating physician responsible for the patient's care.
* **`hospital`:** Healthcare facility or hospital where the patient was treated.
* **`insurance_provider`:** Health insurance company or coverage plan associated with the visit (e.g., Medicare, Aetna, Blue Cross, Cigna, UnitedHealthcare).
* **`billing_amount`:** Total billed charges (in currency units) recorded for the patient's encounter.
* **`room_number`:** Hospital room identifier assigned during the stay.
* **`admission_type`:** Nature or urgency of the admission (e.g., Urgent, Emergency, Elective).
* **`discharge_date`:** Date on which the patient was discharged from the facility.
* **`medication`:** Prescribed or administered medication linked to the case (e.g., Paracetamol, Ibuprofen, Aspirin, Penicillin).
* **`test_results`:** Outcome or classification of diagnostic/medical tests (e.g., Normal, Abnormal, Inconclusive).

## Key Analytical Findings 
Across all 54,860 cleaned records, distributions across demographic, clinical, operational, and financial categories are notably balanced rather than concentrated in a single niche:

* ****1. Patient Demographics**
Age: Spans 13–89 years with a mean of 51.54 years and median of 52.00 years (IQR: 35–68 years), reflecting a nearly uniform spread across adult age groups.

Gender: Nearly equal split between Male (27,449 records, 50.03%) and Female (27,411 records, 49.97%).

Blood Type: Even representation across all eight ABO/Rh types, led by A- (6,882) and lowest for O- (6,788).

* ****2. Clinical Trends**
Medical Conditions: Evenly spread across all six conditions—Arthritis (9,207, 16.78%), Diabetes (9,197, 16.76%), Hypertension (9,131), Obesity (9,127), Cancer (9,121), and Asthma (9,077).

Medications: Nearly identical prescription rates across all five medications—Lipitor (11,018, 20.08%), Ibuprofen (11,002, 20.05%), down to Penicillin (10,932, 19.93%).

Test Results: Balanced roughly one-third split across Abnormal (18,399, 33.54%), Normal (18,302, 33.36%), and Inconclusive (18,159, 33.10%).

* ****3. Hospital Operations**
Admission Types: Balanced across Elective (18,437, 33.61%), Urgent (18,353, 33.45%), and Emergency (18,070, 32.94%).

Length of Stay: Derived from discharge_date - date_of_admission, ranging from 1 to 30 days (mean 15.50 days, median 15.00 days, IQR: 8–23 days).

Annual Admission Trend: Consistent volume of 10,795–11,157 admissions per full year from 2020 through 2023, with partial coverage in 2019 (7,280) and 2024 (3,819).

* ****4. Insurance & Billing**
Overall Billing Spread: Ranges from $9.24 to $52,764.28 across all 54,860 records, with a mean of $25,594.63, median of $25,593.87 (IQR: $13,299.75–$37,847.07), and standard deviation of $14,175.87.

By Insurance Provider: Volume and average charges stay consistent across Medicare (11,018 visits; mean $25,678.09), Cigna (11,115 visits; mean $25,582.23), Blue Cross (10,937 visits; mean $25,639.27), UnitedHealthcare (10,995 visits; mean $25,458.89), and Aetna (10,795 visits; mean $25,615.26).

By Condition & Admission Type: Mean charges cluster tightly across medical conditions (from $25,205.92 for Cancer to $25,859.22 for Obesity) and admission types (Elective: $25,563.34, Emergency: $25,551.13, Urgent: $25,568.44).

## Tech Stack
* **Language:** Python 3
* **Libraries:** Pandas
* **Environment:** Jupyter Notebook
