## Florida Learning Gains Analysis (2024-2025)

**Tools Used:** Microsoft Excel • Pivot Tables • XLOOKUP • Dashboard Development • Exploratory Data Analysis

![Dashboard](images/dashboard.png)

### Project Overview

This project analyzes English Language Arts (ELA) and Mathematics Learning Gains data published by the Florida Department of Education (FLDOE) for the 2024-2025 school year. The objective was to explore statewide learning gain patterns, compare performance across subjects and school levels, and develop an executive dashboard using Microsoft Excel.

Rather than focusing solely on visualization, this project emphasizes a complete analytical workflow including data validation, data integration, feature engineering, exploratory data analysis, and dashboard development.

---

### Business Question

This analysis explores several questions:

- Which Florida districts demonstrate the highest average learning gains?
- How do Mathematics learning gains compare with English Language Arts?
- Do learning gains differ across elementary, middle, high, and combination schools?
- Which districts consistently perform well across both subjects?
- What patterns emerge that could support future educational research?

---

### Dataset

**Source:** Florida Department of Education (FLDOE)

**School Year:** 2024-2025

**Datasets Used:**

- English Language Arts Learning Gains
- Mathematics Learning Gains

---

### Tools Used

- Microsoft Excel
- XLOOKUP
- Let
- IFERROR
- Structured Excel Tables
- Pivot Tables
- Pivot Charts
- Conditional Formatting
- Dashboard Design

---

## Methodology

### Data Preparation

- Imported separate ELA and Mathematics datasets
- Removed report header rows
- Converted datasets into structured Excel Tables
- Validated row counts between datasets
- Identified that School Number was not unique statewide
- Created a composite School Key using District Number and School Number
- Merged datasets using XLOOKUP
- Preserved missing values as blanks rather than replacing them with zeros

### Feature Engineering

Created analytica variables including:

- School Level
- Average ELA Learning Gains
- Average Math Learning Gains
- ELA-Math Difference

### Exploratory Analysis

Used Pivot Tables and Pivot Charts to analyze:

- District-level average learning gains
- School-level learning gains
- Top-performing school districts
- Subject comparisons
- Differences between ELA and Mathematics

---

## Dashboard

The completed dashboard summarizes statewide performance using:

- KPI cards
- School-level comparison chart
- Top 10 districts by ELA learning gains
- Top 10 districts by Mathematics learning gains
- Executive summary of key findings

---

## Key Findings

- Average Mathematics learning gains exceeded average ELA learning gains across Florida districts
- Elementary schools demonstrated the highest average Mathematics learning gains
- High school Mathematics learning gains were substantially lower than elementary and middle school averages. Because Florida calculates high shcool learning gains differently than lower grades, these comparisons should be interpreted with appropriate caution.
- Several university-affiliated laboratory schools and smaller districts ranked among the highest-performing districts.
- Missing values in virtual education programs were preserved as missing data rather than treated as zero performance.

---

## Data Quality Considerations

Several analytical decisions were made to preserve the integrity of the analysis:

- School Number anone was not unique statewide and required creation of a composite School Key
- Missing learning gains values were intentionally preserved rather than imputed
- Virtual education programs with no reported learning gains data generated divide-by-zero error in Pivot Table averages. These observations were investigated and documented rather than removed.

---

## Repository Structure

```text
Florida-Learning-Gains-Analysis/
│
├── README.md
├── Florida_K12_Learning_Gains_Analysis.xlsx
│
├── data/
│   └── raw/
│       ├── ELA_Learning_Gains_2024_2025.xls
│       └── Math_Learning_Gains_2024_2025.xls
│
├── images/
│   ├── 01_dashboard.png
│   ├── 02_analysis_sheet.png
│   ├── 03_pivot_tables.png
│   └── 04_workbook_overview.png
│
└── reports/
    └── Executive_Summary.pdf
```
---

## Skill Demonstrated

- Data Validation
- Data Cleaning
- Data Integration
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Dashboard Development
- Executive Reporting
- Data Storytelling
- Microsoft Excel Analytics

---

**Author:** Lindsey Lewis