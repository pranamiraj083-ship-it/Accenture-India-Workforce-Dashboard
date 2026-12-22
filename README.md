<div align="center">

# Accenture India: HR Analytics Dashboard

**A 5-page Power BI report on workforce, attrition, compensation, performance and hiring for 50,000 employees**

![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-6a0dad?style=flat-square)
![DAX](https://img.shields.io/badge/DAX-45%2B_measures-a100ff?style=flat-square)
![Power Query](https://img.shields.io/badge/Power_Query-11_tables-7500c0?style=flat-square)
![Employees](https://img.shields.io/badge/Employees-50%2C000-460073?style=flat-square)

Page	README ma image path
Workforce Overview	screen_shots/workforce_overview.png
Attrition & Retention	screen_shots/attriton_analysis.png
Compensation Analytics	screen_shots/loan_portfolio.png
Performance & Promotion	screen_shots/porforamnce-promotion_analysis.png
Executive Summary	screen_shots/executive_summary_dashboard.png

</div>

> **Disclaimer:** This is a learning and portfolio project. It is not affiliated with or endorsed by Accenture. The dataset appears to be synthetic, so the figures should not be read as Accenture's actual results.

---

## Contents

1. [Project overview](#1-project-overview)
2. [Business questions](#2-business-questions)
3. [Tools used](#3-tools-used)
4. [Step-by-step methodology](#4-step-by-step-methodology)
5. [Dataset](#5-dataset)
6. [Data model](#6-data-model)
7. [Data preparation](#7-data-preparation-power-query-and-calculated-columns)
8. [DAX measures](#8-dax-measures)
9. [Dashboard design](#9-dashboard-design)
10. [Report pages](#10-report-pages)
11. [Key insights](#11-key-insights)
12. [Data quality notes and recommended fixes](#12-data-quality-notes-and-recommended-fixes)
13. [How to run](#13-how-to-run)
14. [Project structure](#14-project-structure)
15. [Future improvements](#15-future-improvements)
16. [Author and links](#16-author-and-links)

---

## 1. Project overview

This project turns 11 HR data files into one interactive Power BI report for Accenture India. The report covers 50,000 employees across 15 departments, 12 cities and 10 job levels, plus 500,000 recruitment candidates between January 2022 and December 2025.

An HR leader can start on the **Executive Summary** page for the overall picture, then open the other four pages to find the cause of an issue in attrition, pay, performance or hiring.

## 2. Business questions

| Area | Question |
|---|---|
| Workforce | How many employees do we have, where do they work, and what is the gender and department mix? |
| Attrition | How many employees leave, in which departments, cities and job levels, and how long had they stayed? |
| Compensation | What is the payroll, how is pay spread across bands, departments and levels, and is there a gender gap? |
| Performance | How are employees rated, who gets promoted, and how many complete training? |
| Hiring | How do candidates move from application to joining and retention? |
| Leadership | Which departments are healthy, and where should HR act first? |

## 3. Tools used

| Tool | Purpose |
|---|---|
| Power BI Desktop | Data model, DAX and report design |
| Power Query (M) | Importing CSV files, promoting headers, setting data types |
| DAX | KPIs, ratios, ranking logic, a health score, calculated columns |
| CSV | Source data (11 files) |

## 4. Step-by-step methodology

**Step 1: Understand the requirement.** I listed the HR questions above and split them into five pages: workforce, attrition, compensation, performance and an executive summary.

**Step 2: Import the data.** I loaded 11 CSV files with Power Query. For each file I promoted the header row and set data types (text for IDs, whole number for keys and flags, decimal for tenure and experience, date for the calendar).

**Step 3: Build the data model.** I connected the dimension tables (Date, Department, Employee, JobLevel, Location) to the fact tables (Workforce, Attrition, Compensation, Performance, Recruitment, Training) using ID columns. Details are in [section 6](#6-data-model).

**Step 4: Create calculated columns.** I added a salary band, a band sort order and a performance rating category (see [section 7](#7-data-preparation-power-query-and-calculated-columns)).

**Step 5: Write DAX measures.** I stored all measures in a separate `-measure` table, grouped by topic: workforce, attrition, compensation, performance, recruitment and executive scorecard.

**Step 6: Design the layout.** Each page is 1920 × 1080 with a purple theme, a header banner, a left navigation panel with icon buttons, KPI cards at the top and a *Data as on* date card.

**Step 7: Build the visuals.** I used cards, column and bar charts, line charts, donuts, treemaps, scatter charts, a funnel, matrix tables and maps, with a Smart Narrative "Key Insight" box on some pages.

**Step 8: Add interactivity.** Slicers on every page, cross-filtering between visuals, and page-navigation buttons on the left panel.

**Step 9: Validate the numbers.** I rechecked the KPIs against the source CSV files. The results and the issues I found are in [section 12](#12-data-quality-notes-and-recommended-fixes).

**Step 10: Document the project.** This README, with screenshots, the data model, DAX and insights.

## 5. Dataset

| File | Rows | Columns | Description |
|---|---:|---|---|
| `DimDate.csv` | 1,461 | DateKey, Date, Year, Quarter, Month | Calendar, 2022–2025 |
| `DimDepartment.csv` | 15 | DepartmentID, DepartmentName | Technology, Consulting, Operations, Strategy, Finance, HR, Marketing, Data Science, Cloud, Cyber Security, SAP, AI & ML, Legal, Analytics, PMO |
| `DimEmployee.csv` | 50,000 | EmployeeID, EmployeeName, Gender, DepartmentID, LocationID, JobLevelID | Employee master |
| `DimJobLevel.csv` | 10 | JobLevelID, JobLevel | Intern, Analyst, Senior Analyst, Consultant, Senior Consultant, Manager, Senior Manager, Associate Director, Director, Partner |
| `DimLocation.csv` | 12 | LocationID, City | Bengaluru, Hyderabad, Pune, Mumbai, Chennai, Gurugram, Noida, Kolkata, Ahmedabad, Jaipur, Kochi, Indore |
| `FactWorkforce.csv` | 50,000 | EmployeeID, CurrentSalary, TenureYears, YearsExperience, IsActive | One row per employee |
| `FactAttrition.csv` | 8,000 | EmployeeID, EmployeeName, Gender, DepartmentID, LocationID, JobLevelID, AttritionReason | Employees who left |
| `FactCompensation.csv` | 50,000 | EmployeeID, BaseSalary, Bonus, VariablePay | One row per employee |
| `FactPerformance.csv` | 150,000 | EmployeeID, PerformanceRating, PromotedFlag, HighPerformerFlag | 3 records per employee |
| `FactTraining.csv` | 250,000 | EmployeeID, CompletedFlag, CourseCategory | 5 records per employee, 7 course categories |
| `FactRecruitment.csv` | 500,000 | CandidateID, EmployeeID, DateKey, DepartmentID, LocationID, Source, Stage | Stages: Applied, Interviewed, Offered, Joined, Retained; 6 sources |

All dimension keys are unique, and no key in the fact tables is missing from its dimension. The only blank values are the `EmployeeID` values for candidates in `FactRecruitment`, which is expected for candidates who never joined.

## 6. Data model

The model is a star schema with `DimEmployee` at the centre of the employee-level facts.

| From (many) | To (one) | Key | Status |
|---|---|---|---|
| DimEmployee | DimDepartment | DepartmentID | Active |
| DimEmployee | DimJobLevel | JobLevelID | Active |
| DimEmployee | DimLocation | LocationID | Active |
| FactPerformance | DimEmployee | EmployeeID | Active |
| FactTraining | DimEmployee | EmployeeID | Active |
| FactCompensation | DimEmployee | EmployeeID (1:1) | Active |
| FactWorkforce | DimEmployee | EmployeeID (1:1) | Active |
| FactAttrition | DimDepartment, DimLocation, DimJobLevel | DepartmentID, LocationID, JobLevelID | Active |
| FactAttrition | DimEmployee | EmployeeID (1:1) | **Inactive** |
| FactRecruitment | DimDate, DimDepartment, DimLocation | DateKey, DepartmentID, LocationID | Active |

Things worth knowing about this model:

- The link between `FactAttrition` and `DimEmployee` is inactive, so the `Total Attrition` measure activates it with `TREATAS`.
- `DimDate` is connected **only to `FactRecruitment`**. The Year and Quarter slicers therefore filter the hiring trend, not attrition, compensation or performance.
- `FactPerformance` and `FactTraining` have several rows per employee, so counts use `DISTINCTCOUNT` on `EmployeeID`.

## 7. Data preparation: Power Query and calculated columns

**Power Query (applied to every table)**

```m
Source = Csv.Document(File.Contents("C:\power bi\PR4\<File>.csv"), [Delimiter=","]),
#"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
#"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers", { ... })
```

**Calculated columns**

```DAX
Salary Band =                                  // FactCompensation
VAR S = DIVIDE ( FactCompensation[BaseSalary], 100000 )
RETURN
SWITCH ( TRUE (),
    S < 3, "0-3",   S < 6, "3-6",   S < 9, "6-9",   S < 12, "9-12",
    S < 15, "12-15", S < 20, "15-20", S < 30, "20-30", S < 40, "30-40",
    S < 50, "40-50", "50+" )

Salary Band Sort =                             // FactCompensation
VAR S = DIVIDE ( FactCompensation[BaseSalary], 100000 )
RETURN
SWITCH ( TRUE (), S < 3, 1, S < 6, 2, S < 9, 3, S < 12, 4, S < 15, 5,
                  S < 20, 6, S < 30, 7, S < 40, 8, S < 50, 9, 10 )

Performance Rating Category =                  // DimEmployee
VAR R = ROUND ( AVERAGE ( FactPerformance[PerformanceRating] ), 0 )
RETURN
SWITCH ( R, 1, "1 - Low", 2, "2 - Below Avg", 3, "3 - Average",
            4, "4 - High", 5, "5 - Outstanding", "Not Rated" )
```

## 8. DAX measures

All measures live in a dedicated `-measure` table (a few are on the fact tables).

### 8.1 Workforce

```DAX
Total Employees = DISTINCTCOUNT ( DimEmployee[EmployeeID] )

Active Employees =
CALCULATE ( DISTINCTCOUNT ( FactWorkforce[EmployeeID] ), FactWorkforce[IsActive] = 1 )

Average Tenure     = AVERAGE ( FactWorkforce[TenureYears] )
Average Experience = AVERAGE ( FactWorkforce[YearsExperience] )

Gender Ratio =
VAR MaleCount   = CALCULATE ( [Total Employees], DimEmployee[Gender] = "Male" )
VAR FemaleCount = CALCULATE ( [Total Employees], DimEmployee[Gender] = "Female" )
RETURN
    FORMAT ( DIVIDE ( MaleCount, [Total Employees] ), "0%" ) & " : "
        & FORMAT ( DIVIDE ( FemaleCount, [Total Employees] ), "0%" )

Employee % of Total =
DIVIDE ( [Total Employees],
         CALCULATE ( [Total Employees], ALL ( DimDepartment[DepartmentName] ) ) )

Dashboard Date = "Data as on: " & FORMAT ( MAX ( DimDate[Date] ), "dd mmm yyyy" )
```

### 8.2 Attrition and retention

```DAX
Total Attrition =
CALCULATE ( DISTINCTCOUNT ( FactAttrition[EmployeeID] ),
            TREATAS ( VALUES ( DimEmployee[EmployeeID] ), FactAttrition[EmployeeID] ) )

Attrition Rate = DIVIDE ( [Total Attrition], [Total Employees], 0 )
Retention Rate = 1 - [Attrition Rate]
Attrition Rate by Department = [Attrition Rate]

Average Exit Tenure =
CALCULATE ( AVERAGE ( FactWorkforce[TenureYears] ),
            TREATAS ( VALUES ( FactAttrition[EmployeeID] ), FactWorkforce[EmployeeID] ) )

Attrition Share =
DIVIDE ( [Total Attrition], CALCULATE ( [Total Attrition], ALL ( DimDepartment ) ), 0 )
```

### 8.3 Compensation

```DAX
Total Base Salary     = SUM ( FactCompensation[BaseSalary] )
Total Bonus           = SUM ( FactCompensation[Bonus] )
Total Variable Pay    = SUM ( FactCompensation[VariablePay] )
Total Compensation    = [Total Base Salary] + [Total Bonus] + [Total Variable Pay]
Total Payroll         = SUM ( FactCompensation[BaseSalary] ) + SUM ( FactCompensation[Bonus] ) + SUM ( FactCompensation[VariablePay] )
Total Payroll (Cr)    = DIVIDE ( [Total Payroll], 10000000 )
Total Workforce Cost  = SUM ( FactCompensation[BaseSalary] )

Average Salary        = AVERAGE ( FactCompensation[BaseSalary] )
Average Salary LPA    = DIVIDE ( AVERAGE ( FactCompensation[BaseSalary] ), 100000 )
Median Salary         = MEDIAN ( FactCompensation[BaseSalary] )
Median Salary (LPA)   = DIVIDE ( MEDIAN ( FactCompensation[BaseSalary] ), 100000 )
Highest Salary        = MAX ( FactCompensation[BaseSalary] )
Highest Salary (LPA)  = DIVIDE ( MAX ( FactCompensation[BaseSalary] ), 100000 )
minimum Salary lpa    = DIVIDE ( MIN ( FactWorkforce[CurrentSalary] ), 100000 )
Average Current Salary (LPA) = DIVIDE ( AVERAGE ( FactWorkforce[CurrentSalary] ), 100000 )   // on FactWorkforce

Average Bonus         = AVERAGE ( FactCompensation[Bonus] )
Average Variable Pay  = AVERAGE ( FactCompensation[VariablePay] )
Bonus Percentage      = DIVIDE ( [Total Bonus], [Total Compensation], 0 )
Variable Pay Percentage = DIVIDE ( [Total Variable Pay], [Total Compensation], 0 )
Employees Covered     = DISTINCTCOUNT ( FactCompensation[EmployeeID] )
```

### 8.4 Performance, promotion and training

```DAX
Average Performance Rating = AVERAGE ( FactPerformance[PerformanceRating] )

High Performers =
CALCULATE ( DISTINCTCOUNT ( FactPerformance[EmployeeID] ), FactPerformance[HighPerformerFlag] = 1 )

Promoted Employees =                                       // on FactPerformance
CALCULATE ( DISTINCTCOUNT ( FactPerformance[EmployeeID] ), FactPerformance[PromotedFlag] = 1 )

Promotion Rate =
DIVIDE ( CALCULATE ( DISTINCTCOUNT ( FactPerformance[EmployeeID] ),
                     FactPerformance[PromotedFlag] = 1 ),
         [Total Employees], 0 )

high performance rate = DIVIDE ( [High Performers], [Total Employees], 0 )   // on FactPerformance

Training Completion Rate =
DIVIDE ( CALCULATE ( COUNTROWS ( FactTraining ), FactTraining[CompletedFlag] = 1 ),
         COUNTROWS ( FactTraining ), 0 )
```

### 8.5 Recruitment

```DAX
Total Candidates = DISTINCTCOUNT ( FactRecruitment[CandidateID] )

Joined Candidates =
CALCULATE ( DISTINCTCOUNT ( FactRecruitment[CandidateID] ), FactRecruitment[Stage] = "Joined" )

Recruitment Conversion Rate = DIVIDE ( [Joined Candidates], [Total Candidates], 0 )
```

### 8.6 Executive scorecard

```DAX
Health Score =
VAR PerformanceScore = DIVIDE ( [Avg Performance Rating], 5, 0 ) * 100
VAR RetentionScore   = ( 1 - [Attrition Rate] ) * 100
VAR PromotionScore   = MIN ( DIVIDE ( [Promotion Rate], 0.10, 0 ), 1 ) * 100
RETURN
    ( PerformanceScore * 0.40 ) + ( RetentionScore * 0.30 ) + ( PromotionScore * 0.30 )
```

The health score weights performance at 40%, retention at 30% and promotion at 30%. Promotion is capped at a 10% target.

## 9. Dashboard design

| Element | Choice |
|---|---|
| Canvas | 1920 × 1080 on all five pages |
| Theme | Purple and white, with a header banner and a short subtitle on each page |
| Navigation | Left panel with icon buttons (Workforce Overview, Attrition & Retention, Compensation Analytics, Performance & Promotion, Executive Summary) |
| KPIs | Four or five cards at the top of every page |
| Filters | Slicers for year, quarter, department, city, job level and gender, depending on the page |
| Freshness | A dynamic *Data as on: 31 Dec 2025* label from the `Dashboard Date` measure |
| Storytelling | Smart Narrative "Key Insight" boxes on the workforce and attrition pages |
| Geography | Maps of the 12 cities with bubble size by employees, attrition or high performers |

## 10. Report pages

### Page 1: Workforce Overview

![Workforce Overview](screenshots/01-workforce-overview.png)

- **KPIs:** Total Employees 50K, Active Employees 48K, Attrition Rate 16.0%, Average Tenure 10.26 years, Gender Ratio 61% : 39%.
- **Visuals:** hiring trend by month, employees by department, gender donut, department summary matrix, city map and key insight text.
- **Slicers:** year, quarter, department, city, job level, gender.

### Page 2: Attrition & Retention

![Attrition & Retention](screenshots/02-attrition-retention.png)

- **KPIs:** Total Attrition 8K, Attrition Rate 16.0%, Retention Rate 84.0%, Average Exit Tenure 10.2 years.
- **Visuals:** attrition by department and job level, retention by job level, gender donut, city map, department detail table and a treemap of departments as a risk view.
- **Slicers:** year, city, gender, job level, department.

### Page 3: Compensation Analytics

![Compensation Analytics](screenshots/03-compensation-analytics.png)

- **KPIs:** Total Payroll ₹16.53K crore, Average Salary 26.48 LPA, Highest Salary 50.00 LPA, Median Salary 26.49 LPA, 50K employees covered.
- **Visuals:** salary distribution by band, average salary by department, job level and gender, city map, department × job-level compensation table and a salary vs experience scatter.
- **Slicers:** department, city, job level, gender.

### Page 4: Performance & Promotion

![Performance & Promotion](screenshots/04-performance-promotion.png)

- **KPIs:** High Performers 23K, Training Completion 92.01%, Promotion Rate 24.52%, Average Performance Rating 3.6 / 5.
- **Visuals:** rating distribution, promotions by department, training completion donut, high performers by department, talent scorecard table and a high-performer city map.
- **Slicers:** department, city, gender and job level.

### Page 5: Executive Summary

![Executive Summary](screenshots/05-executive-summary.png)

- **KPIs:** Total Employees 50K, High Performers 23K, Attrition Rate 16.0%, Promotion Rate 24.52%, Average Salary 26.48 LPA.
- **Visuals:** hiring funnel (Applied to Retained), attrition vs salary scatter by department, department health scorecard, workforce cost treemap and an employee map.

## 11. Key insights

All figures were checked against the source CSV files.

**Workforce**
- The company has **50,000 employees**, 60.78% male and 39.22% female.
- **SAP** is the largest department (3,477 employees) and **Cyber Security** the smallest (3,206).
- Average tenure is **10.26 years** and average experience is **12.77 years**.

**Attrition**
- **8,000 employees left**, an attrition rate of **16.0%**.
- Attrition is highest in **Finance (16.76%)**, **Data Science (16.71%)** and **AI & ML (16.69%)**, and lowest in **Analytics (15.21%)**.
- By city, **Bengaluru (16.98%)** is highest and **Indore (15.01%)** lowest.
- **Consultants** have the weakest retention at **82.8%**, and **Directors** the best at **84.8%**.
- The five exit reasons are almost equal in share (about 19% to 20% each), so no single cause stands out.

**Compensation**
- Total payroll is **₹16,529.69 crore**: base ₹13,237.77 crore, plus bonus (12.3% of payroll) and variable pay (7.6%).
- Average and median base salary are about **26.5 LPA**, and the highest is **49.99 LPA**.
- Men and women have the same average base salary (26.48 LPA), so no gender pay gap is visible in this data.
- The salary spread is even: about 10,600 employees in each of the 20–30, 30–40 and 40–50 LPA bands.

**Performance and learning**
- The average rating is **3.58 / 5**; rating 4 is the most common (40% of records).
- **24.52%** of employees (12,260) were promoted, led by SAP (865), PMO (849) and Finance (843).
- **22,659 employees** (45%) were flagged as high performers at least once.
- Training completion is **92.01%**.

**Hiring**
- Of 274,824 applicants, **40.0%** reach interview, **45.6%** of those get an offer, **79.6%** of offers join, and **63.0%** of joiners are retained.
- About **10,000 candidates join every year** (2022: 10,053; 2023: 9,851; 2024: 10,031; 2025: 9,971), so hiring is flat.

**Executive health**
- Using the `Health Score` logic on the whole company, the score is about **83.8 / 100**.

## 12. Data quality notes and recommended fixes

I compared every headline KPI with the CSV files. Most match exactly, but I found the points below. They are useful to know before presenting the dashboard.

| # | Finding | Impact | Suggested fix |
|---|---|---|---|
| 1 | The **Compensation page header** reads "Loan Portfolio Analysis" with a loan subtitle, which looks left over from another project. | Confusing title | Rename to *Compensation Analytics* and update the subtitle |
| 2 | **Active Employees = 48K**, but 8,000 employees have left. In `FactWorkforce`, only 1,994 employees have `IsActive = 0`, and 7,690 of the 8,000 leavers are still flagged active. | Active count looks too high | Use *Total Employees − Total Attrition* (about 42,000) |
| 3 | **Retention by Job Level** shows a **(Blank)** point at 100%, which also triggers a misleading key insight. It happens because the blank category returns 0 attrition. The real range is 82.8% to 84.8%. | Chart and insight are misleading | Use the fixed measure below |
| 4 | The **Year and Quarter slicers** only affect recruitment, because the date table connects to `FactRecruitment` only. | Slicers look broader than they are | Rename them or add dates to the attrition and performance data |
| 5 | **Two salary definitions** are used: Base salary (26.48 LPA average, 50.00 max) and current salary (31.45 LPA average, 59.99 max). | Numbers differ between pages | Label each visual clearly |
| 6 | `FactPerformance` has 3 records per employee and no date. *High Performers* and *Promotion Rate* count an employee once if flagged in any record. | No performance trend by year | Add a review year to the data |
| 7 | The **Health Score** promotion part is capped at a 10% target, but promotion is 24.5%, so every department scores 100 on it. | Weaker differentiation | Use a higher target or a different cap |
| 8 | In the data, **tenure exceeds total experience** for about 39% of employees, and salary has almost no link with experience (correlation 0.008). | Typical of synthetic data | Mention it as a data limitation |
| 9 | **Workforce Cost by Department** uses base salary only, not total compensation. | Understates cost | Use `Total Compensation` |
| 10 | The **Salary Band chart** is not in band order, even though a sort column exists. | Hard to read | Set *Sort by column* to `Salary Band Sort` |
| 11 | Small label issues: `total_employees`, `minimum Salary lpa`, and lowercase chart titles. | Polish | Use consistent title case |

**Suggested DAX fixes** (I have not run these in Power BI, so please test them first):

```DAX
Retention Rate (Fixed) =
IF ( [Total Employees] = 0, BLANK (), 1 - [Attrition Rate] )

Active Employees (Adjusted) =
[Total Employees] - [Total Attrition]
```

## 13. How to run

1. Install **Power BI Desktop** (latest version).
2. Download `pr4.pbix` and the 11 CSV files.
3. Open `pr4.pbix`.
4. If the data does not refresh, go to **Transform data → Data source settings → Change source** and point the files to your folder. The original path is `C:\power bi\PR4\`.
5. Use the left-hand buttons to move between pages. In Power BI Desktop, hold **Ctrl** and click.

## 14. Project structure

```text
├── README.md
├── pr4.pbix
├── data/
│   ├── DimDate.csv        ├── FactWorkforce.csv
│   ├── DimDepartment.csv  ├── FactAttrition.csv
│   ├── DimEmployee.csv    ├── FactCompensation.csv
│   ├── DimJobLevel.csv    ├── FactPerformance.csv
│   ├── DimLocation.csv    ├── FactTraining.csv
│   └──                    └── FactRecruitment.csv
└── screenshots/
    ├── 01-workforce-overview.png
    ├── 02-attrition-retention.png
    ├── 03-compensation-analytics.png
    ├── 04-performance-promotion.png
    └── 05-executive-summary.png
```

## 15. Future improvements

- Add a review year to performance and attrition data to enable true year-on-year analysis.
- Add an attrition-reason chart (the data is available but not yet shown).
- Add a drill-through page for a single employee or department.
- Add a tooltip page and bookmarks for a guided executive view.
- Add a training analysis by course category.
- Publish to Power BI Service with scheduled refresh.

## 16. Author and links

**[Your Name]**
Aspiring Data Analyst | Power BI · DAX · Power Query

- GitHub: [pranamiraj083-ship-it](https://github.com/pranamiraj083-ship-it)
- Project repository: (https://github.com/pranamiraj083-ship-it/Accenture-India-Workforce-Dashboard/tree/main)

*If you found this project useful, please give it a star.*
