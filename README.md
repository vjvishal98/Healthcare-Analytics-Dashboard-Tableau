# 🏥 Healthcare Analytics Dashboard

An interactive healthcare analytics project built using **Tableau**, designed to explore patient admissions, hospital operations, billing patterns, insurance coverage, and discharge status through data visualization.

[![Tableau Public](https://img.shields.io/badge/Tableau-Public-1F4E79?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/vishal.joshi3818/viz/Helthcare_Analytics/Healthcare_Analytics_Dashboard_1?publish=yes)

## 🔗 Live Dashboard

[**View the Interactive Healthcare Analytics Dashboard on Tableau Public**](https://public.tableau.com/app/profile/vishal.joshi3818/viz/Helthcare_Analytics/Healthcare_Analytics_Dashboard_1?publish=yes)

## 📌 Project Objectives

- Monitor patient admissions and emergency admission rates.
- Analyze monthly and day-wise patient admission patterns.
- Compare patient volumes across hospital departments and age groups.
- Evaluate hospital billing and average length of stay.
- Explore insurance provider distribution and patient discharge status.
- Support exploratory, data-driven healthcare decision-making.

## 📊 Key Performance Indicators (KPIs)

| KPI | Description |
| --- | --- |
| Total Patients | Count of records in the underlying patient data table |
| Average Stay | Average length of hospital stay in days |
| Average Bill | Average patient bill in USD |
| Total Billing | Sum of patient bills in USD |
| Emergency Admissions | Distinct patient IDs associated with emergency admissions |
| Emergency Rate | Emergency patient count divided by the distinct total patient count |

## 📈 Dashboard Features

The Tableau workbook contains **2 dashboards and 14 worksheets**, including six KPI worksheets and eight analytical visualizations.

### Dashboard 1 — Patient Admissions & Billing

| Visualization | Purpose |
| --- | --- |
| Admissions by Department | Compare distinct patient counts across departments |
| Monthly Patient Admissions | Explore patient admission patterns by month |
| Age Group vs Admission Type | Explore age-group and admission-type segments |
| Billing by Gender | Compare average billing by gender, with total billing also included in the view's detail |

### Dashboard 2 — Hospital Operations & Insurance

| Visualization | Purpose |
| --- | --- |
| Daywise Admission | Explore patient counts by day of the week |
| Patient Discharge Status | Compare patient counts across discharge categories |
| Patients by Insurance Provider | Analyze patient distribution by insurance provider |
| Average Bill by Department | Compare average hospital bills across departments |

Both dashboards contain KPI cards. Configured dashboard filter actions enable users to select chart marks and explore related views interactively.

## 🗂️ Dataset Overview

The workbook uses the `healthcare_pivot_practice_cleaned` data source, packaged as a Tableau Hyper extract.

| Field | Description |
| --- | --- |
| Patient_ID | Patient identifier |
| Age | Patient age |
| Age_Group | Age category |
| Gender | Patient gender |
| Admission_Date | Date of admission |
| Admission_Month | Admission month |
| Admission_Day | Admission day |
| Department | Hospital department |
| Admission_Type | Type of admission |
| Insurance_Provider | Insurance provider |
| Length_of_Stay_Days | Duration of hospital stay |
| Total_Bill_USD | Patient bill in US dollars |
| Discharge_Status | Patient discharge category |

## 🧮 Tableau Calculated Fields

### Emergency Admissions

```tableau
COUNTD(
    IF [Admission_Type] = "Emergency"
    THEN [Patient_ID]
    END
)
```

### Emergency Admission Rate

```tableau
COUNTD(
    IF [Admission_Type] = "Emergency"
    THEN [Patient_ID]
    END
)
/
COUNTD([Patient_ID])
```

### Average Length of Stay

```tableau
AVG([Length_of_Stay_Days])
```

### Average Bill

```tableau
AVG([Total_Bill_USD])
```

### Total Billing

```tableau
SUM([Total_Bill_USD])
```

The workbook also contains calculated fields for grouping age categories, standardizing discharge labels, and categorizing insurance providers.

## 🛠️ Tools & Skills

- Tableau Desktop / Tableau Public
- Tableau Packaged Workbook (`.twbx`)
- Tableau Hyper data extracts (`.hyper`)
- Calculated fields and aggregations
- Exploratory data analysis (EDA)
- KPI development and dashboard design
- Interactive filter actions
- Healthcare data visualization and business intelligence

## 🔍 Business Questions Addressed

- Which hospital departments have the highest patient volumes?
- How do admissions vary across months and days of the week?
- What proportion of distinct patients have emergency admissions?
- How does average billing vary by department and gender?
- Which insurance providers serve the most patients?
- How are patients distributed across discharge categories?

## 📁 Repository Structure

```text
Healthcare-Analytics-Dashboard/
├── Helthcare_Analytics.twbx
└── README.md
```

The original workbook filename is preserved so it matches the uploaded Tableau file.

## 🚀 How to Use

1. Open the live dashboard using the Tableau Public link above, or download `Helthcare_Analytics.twbx` from this repository.
2. Open the packaged workbook in Tableau Desktop or a compatible Tableau Public desktop application.
3. Explore the KPI cards and both dashboard pages.
4. Select chart marks to apply the configured interactive filters.

## 📝 Data & Metric Notes

- The total-patient KPI currently counts data-table records, whereas emergency admissions and several charts count distinct patient IDs. If a patient can appear in multiple records, these counts may differ.
- The gender billing view is titled “Total Billing by Gender” in the workbook, but its plotted measure is average billing. Total billing is included in the mark detail.
- Dataset origin, record count, and numerical findings have not been independently verified here.
- Before publishing the packaged workbook on GitHub, ensure that the embedded healthcare data is synthetic or appropriately de-identified and authorized for public sharing.

## 👨‍💻 Author

**Vishal Joshi**

[Tableau Public Profile](https://public.tableau.com/app/profile/vishal.joshi3818)

---

If you find this project useful, consider giving the repository a ⭐.
