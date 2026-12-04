# 🏥 Healthcare Dataset & Billing Analysis

## 📌 Project Overview

Healthcare data plays a critical role in understanding patient populations, clinical demand, hospital resource utilization, and insurance reimbursement patterns. Analyzing structured clinical and billing records helps uncover operational trends and financial consistency across providers and care settings.

This project focuses on analyzing healthcare patient, clinical, operational, and billing records using Python and Data Analytics techniques. The main objective is to examine patient demographics, medical condition prevalence, hospital stay and admission workflows, and billing variations across insurance providers and diagnoses.

The project uses a Healthcare dataset containing **54,966** original records and **15** original columns. After data cleaning and validation (removing duplicate records and **106** invalid zero/negative billing entries), the cleaned dataset contains **54,860** records and **15** columns (`cleaned_healthcare_dataset.csv`).

---

## 🎯 Project Objectives

- Analyze the demographic profile of patients across age, gender, and blood type.
- Examine the prevalence of medical conditions, prescribed medications, and diagnostic test outcomes.
- Evaluate hospital operational workload across admission types, length of stay, and yearly admission trends.
- Compare billing amounts across insurance providers, medical conditions, and admission types.
- Audit data quality, date chronology, and statistical outliers to ensure reliable exploratory findings.
- Generate clear visual insights across four analytical pillars to support healthcare operations and billing review.

---

## 📂 Dataset Information

- **Dataset Name:** `healthcare_dataset.csv` (cleaned output: `cleaned_healthcare_dataset.csv`)
- **Original Records:** 54,966
- **Final Records After Cleaning:** 54,860
- **Original Columns:** 15
- **Final Columns After Cleaning:** 15

### Important Dataset Features

| Column | Description |
| :--- | :--- |
| `name` | Patient full name |
| `age` | Age of the patient in years (range: 13–89) |
| `gender` | Recorded gender of the patient (`Male`, `Female`) |
| `blood_type` | Patient ABO/Rh blood group (`A+`, `A-`, `B+`, `B-`, `AB+`, `AB-`, `O+`, `O-`) |
| `medical_condition` | Primary diagnosed condition (`Arthritis`, `Asthma`, `Cancer`, `Diabetes`, `Hypertension`, `Obesity`) |
| `date_of_admission` | Date the patient was admitted to the hospital (`datetime64[us]`) |
| `doctor` | Attending physician name |
| `hospital` | Name of the treating hospital facility |
| `insurance_provider` | Payer covering the visit (`Aetna`, `Blue Cross`, `Cigna`, `Medicare`, `UnitedHealthcare`) |
| `billing_amount` | Total billed charge for the hospital visit in USD (`> $0`) |
| `room_number` | Assigned hospital room number |
| `admission_type` | Category of admission (`Elective`, `Emergency`, `Urgent`) |
| `discharge_date` | Date the patient was discharged from the hospital (`datetime64[us]`) |
| `medication` | Prescribed medication (`Aspirin`, `Ibuprofen`, `Lipitor`, `Paracetamol`, `Penicillin`) |
| `test_results` | Diagnostic test outcome (`Abnormal`, `Inconclusive`, `Normal`) |

---

## 🛠️ Tools and Technologies

- Python
- Jupyter Notebook
- Anaconda
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## 🧹 Data Cleaning and Preprocessing

The following data cleaning and validation activities were performed:

1. Loaded the original Healthcare dataset (`healthcare_dataset.csv`).
2. Inspected dataset structure, row/column counts, and initial data types.
3. Standardized all 15 column names into consistent `snake_case` format.
4. Checked missing values across all columns, confirming **0** null entries.
5. Identified and removed duplicate records to ensure row uniqueness.
6. Audited admission and discharge date chronology (`discharge_date >= date_of_admission`).
7. Inspected `billing_amount` values and removed **106** invalid zero or negative billing records (`billing_amount <= 0`), leaving **54,860** valid positive-billing records.
8. Verified pre-conversion date column storage (`str`), converted `date_of_admission` and `discharge_date` using `pd.to_datetime()`, and confirmed `datetime64[us]` types.
9. Performed a random 10-row spot check (`df.sample(10)`) to verify formatting and consistency across fields.
10. Checked for statistical outliers across `age`, `billing_amount`, and `room_number` using the Interquartile Range (`IQR`) method (`Q1 - 1.5 * IQR` to `Q3 + 1.5 * IQR`), confirming **0** outliers.
11. Exported the verified dataset as `cleaned_healthcare_dataset.csv` (**54,860** records, **15** columns).

---

## ⚙️ Feature Derivation & Analytical Preparation

To support operational and multi-pillar exploratory analysis, key analytical metrics were derived and structured:

### 1. Length of Stay (Days)

Calculates total inpatient duration from admission and discharge dates:

`length_of_stay = (discharge_date - date_of_admission).dt.days`

### 2. Admission Year

Extracts the calendar year from `date_of_admission` to track multi-year admission volume trends:

`admission_year = date_of_admission.dt.year`

These derived fields help evaluate hospital stay durations (1–30 days) and annual patient volume across 2019–2024.

---

## 📊 Exploratory Data Analysis (EDA)

The project includes **12 core visualizations** organized across four analytical pillars:

- **1. Patient Demographics Analysis:** Age distribution, gender composition, and ABO/Rh blood type frequency.
- **2. Clinical Trends Analysis:** Medical condition prevalence, prescribed medication counts, and diagnostic test result distributions.
- **3. Hospital Operations Analysis:** Admission type share (`Elective`, `Urgent`, `Emergency`), length-of-stay distribution, and yearly admission trends.
- **4. Insurance & Billing Analysis:** Overall billing spread, billing comparison by insurance provider, and billing comparison across medical conditions and admission types.

---

## 💡 Key Insights

The analysis identified the following findings across the **54,860** cleaned records:

1. **Balanced Demographics:** Patient ages span **13 to 89 years** (mean **51.54**, median **52.00**), gender is nearly evenly split (**50.03% Male**, **49.97% Female**), and all eight blood types appear in nearly equal proportions (**6,788–6,882** records each).
2. **Uniform Clinical Distribution:** All six medical conditions (**16.45%–16.78%** each), five prescribed medications (**19.93%–20.08%** each), and three diagnostic test outcomes (**Abnormal 33.54%**, **Normal 33.36%**, **Inconclusive 33.10%**) are evenly represented.
3. **Steady Operational Flow:** Admissions split evenly across **Elective (33.61%)**, **Urgent (33.45%)**, and **Emergency (32.94%)**, with hospital stays ranging from **1 to 30 days** (mean **15.50** days, median **15.00** days).
4. **Consistent Annual Volume:** Full calendar years from **2020 through 2023** maintain steady intake between **10,795 and 11,157** admissions per year, while **2019** (**7,280**) and **2024** (**3,819**) reflect partial-year coverage.
5. **Symmetric Billing Spread:** Positive charges span **$9.24 to $52,764.28** around a mean of **$25,594.63** and median of **$25,593.87** (IQR: **$13,299.75–$37,847.07**), with zero statistical outliers.
6. **Consistent Payer & Condition Charges:** Average charges remain tightly clustered across all five insurance providers (**$25,458.89–$25,678.09**), six medical conditions (**$25,205.92–$25,859.22**), and three admission types (**$25,551.13–$25,568.44**).

---

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Install Python and Anaconda.
3. Open Jupyter Notebook.
4. Open `healthcare_eda_and_visualization.ipynb` (or your notebook filename).
5. Make sure `healthcare_dataset.csv` is in the same project folder.
6. Run the notebook cells step by step.

### Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn
