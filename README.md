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

## Tech Stack
* **Language:** Python 3
* **Libraries:** Pandas
* **Environment:** Jupyter Notebook
