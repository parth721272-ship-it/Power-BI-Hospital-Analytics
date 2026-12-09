# 🏥 Hospital Patient Analytics Dashboard | Power BI

### Healthcare Data Analysis Project | Microsoft Power BI

## 📌 Project Overview

This project focuses on analyzing hospital and patient data using Microsoft Power BI.

The dashboard transforms healthcare records into interactive reports covering patient volume, hospital billing, admissions, medical conditions, insurance providers, and length of stay.

The objective is to make healthcare data easier to explore and support data-driven operational analysis.

## 🎯 Project Objectives

- Analyze patient and hospital information.
- Explore patient admissions over time.
- Examine billing and revenue patterns.
- Compare patient counts across medical conditions.
- Analyze hospital and insurance provider information.
- Organize patient-level details for interactive exploration.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development |
| Power Query Editor | Data cleaning and transformation |
| CSV | Source datasets |
| Data Visualization | Healthcare reporting |

## 📂 Dataset Overview

**Main dataset:** `healthcare_dataset.csv`

**Lookup dataset:** `Condition_Dept_Lookup.csv`

The project uses the Healthcare Dataset from Kaggle.

Source: [Healthcare Dataset – Kaggle](https://www.kaggle.com/datasets/prasad22/healthcare-dataset)

The lookup table maps medical conditions to departments, including:

- Cancer – Oncology
- Diabetes – Endocrinology
- Hypertension – Cardiology
- Obesity – Bariatrics
- Asthma – Pulmonology
- Arthritis – Rheumatology

## 🔄 Data Preparation with Power Query

The data preparation workflow includes:

- Promoting headers and setting appropriate data types.
- Creating admission year and month fields.
- Calculating patient length of stay.
- Creating patient index identifiers.
- Grouping patients into age categories.
- Creating billing tiers and stay categories.
- Creating analytical risk flags.
- Preparing summary tables for hospitals, conditions, insurance, and monthly admissions.

### Important Derived Fields

| Field | Purpose |
|---|---|
| Admission_Year | Year of admission |
| Admission_Month | Admission month |
| Length_of_Stay_Days | Difference between admission and discharge dates |
| Age_Category | Patient age grouping |
| Billing_Tier | Billing amount grouping |
| Stay_Category | Length-of-stay grouping |
| Risk_Flag | Dataset-based test-result categorization |
| Billing_Amount_Fixed | Absolute billing amount |

## 📊 Dashboard Pages

### 1. Hospital Patient Analytics Dashboard

The main dashboard provides an overview of healthcare operations through:

- Total patient count
- Total billing revenue
- Average billing
- Average length of stay
- Patient count by medical condition
- Patient distribution by insurance provider
- Monthly admission trends
- Top 10 hospitals by billing revenue

### 2. Patient Detail Table

Provides patient-level information for detailed exploration and review of individual records.

### 3. Billing Analysis

Focuses on billing-related information to support analysis of healthcare costs and billing patterns.

## 🔍 Summary Analysis

The Power Query model includes summary tables:

- **Condition_Summary:** Patient count, average billing, and average length of stay by medical condition.
- **Hospital_Summary:** Patient count, total billing revenue, and average billing by hospital.
- **Insurance_Summary:** Covered patient count, total claims, and average claim by insurance provider.
- **Monthly_Admissions:** Monthly patient count and revenue by admission year and month.

## 💡 Business Value

This dashboard demonstrates how healthcare data can be organized into meaningful business intelligence reports.

It can help users:

- Monitor patient admission patterns.
- Compare billing across hospitals.
- Explore medical condition distributions.
- Review insurance-related claims.
- Understand patient length of stay.
- Identify areas requiring further operational investigation.

*Important: This project is for analytical and educational purposes. Dataset-based risk flags are not clinical diagnoses, and billing patterns do not establish medical necessity or treatment outcomes.*

## 📁 Repository Structure

```text
Power-BI-Hospital-Analytics/
│
├── README.md
│
└── RW PR2/
    │
    ├── PR_2.pbix
    │
    └── Data/
        ├── healthcare_dataset.csv
        └── Condition_Dept_Lookup.csv
```

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open Microsoft Power BI Desktop.
3. Open `RW PR2/PR_2.pbix`.
4. If required, update the source paths for both CSV files.
5. Select **Home → Refresh**.
6. Explore the three report pages and available filters.

## 📚 Skills Demonstrated

- Microsoft Power BI
- Power Query
- Data Cleaning and Transformation
- Healthcare Data Analysis
- Data Modeling and Summary Tables
- Data Visualization
- KPI Reporting
- Dashboard Development
- Business Intelligence

## 👨‍💻 Author

**Parth Patel**

Aspiring Data Analyst | Power BI | Excel | SQL | Python

📍 Surat, Gujarat, India

---

⭐ Explore the repository to review the healthcare dataset and Power BI dashboard.
