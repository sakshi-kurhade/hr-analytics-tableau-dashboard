# HR Analytics Tableau Dashboard

An interactive **HR Analytics Dashboard** built in Tableau to monitor workforce headcount, employee attrition, demographic trends, and job satisfaction across departments, roles, and education backgrounds.

**Live Interactive Preview (GitHub Pages):** https://sakshi-kurhade.github.io/hr-analytics-tableau-dashboard/

---

## Dashboard Walkthrough

https://github.com/sakshi-kurhade/hr-analytics-tableau-dashboard/raw/main/Recording%20tableau%20project.mp4

> The GitHub Pages site renders an interactive web version of all 7 Tableau dashboard views (`KPI`, `Attrition by Gender`, `Department Wise Attrition`, `No. of Employee by Age Group` with live `Bin Size` slider, `Job Satisfaction Rating` highlight table, `Education Field wise Attrition`, and `Attrition Rate by Gender for Different Age Group` multi-donut) with live `Education` filtering and click-to-cross-filter directly from the `HR_Data_Tableau_Project.xlsx` dataset.

---

## Key Metrics (Overall Dataset)

| Metric | Value |
| --- | --- |
| **Total Employees** | 1,470 |
| **Active Employees** | 1,233 |
| **Attrition Count** | 237 |
| **Attrition Rate** | 16.12% |
| **Average Age** | 36.92 |

---

## Repository Contents

| File | Description |
| --- | --- |
| `index.html` | Live interactive GitHub Pages dashboard (all 7 visuals, Education filter, Bin Size slider, cross-filtering, and video walkthrough tab) |
| `HR_Data_Tableau_Project.twb` | Tableau workbook containing 7 worksheets and the `HR analytics dashboards` dashboard |
| `HR_Data_Tableau_Project.xlsx` | Source HR dataset (`HR data` sheet: 1,470 employee records, 39 columns) |
| `Recording tableau project.mp4` | Screen recording walkthrough of the dashboard |

---

## Dashboard Architecture & Worksheets

The `HR analytics dashboards` view is driven by a global **Education** filter and consists of seven worksheets:

1. **`KPI`** — Single-sheet executive KPI banner using `Measure Names` and `Measure Values` for Total Employees, Attrition Count, Attrition Rate, Active Employee, and Average Age.
2. **`Attrition by Gender`** — Synchronized dual-axis horizontal **lollipop chart** comparing attrition headcount by gender.
3. **`Department Wise Attrition`** — **Pie chart** showing departmental attrition breakdown with count and `% of Total` quick table calculation labels.
4. **`No. of Employee by Age Group`** — **Histogram** built on `Age (bin)` with an interactive **Bin Size** parameter control (range `2`–`10`, default `2`).
5. **`Job Satisfaction Rating`** — **Highlight table** mapping `Job Role` against discrete `Job Satisfaction` ratings (`1`–`4`) with headcounts and Grand Totals.
6. **`Education Field wise Attrition`** — Sorted horizontal **bar chart** ranking employee departures across academic fields.
7. **`Attrition Rate by Gender for Different Age Group`** — Dual-axis **multi-donut chart** (`MIN(1)`) breaking down attrition across 5 career stages (`Under 25`, `25 - 34`, `35 - 44`, `45 - 54`, `Over 55`) and gender.

---

## Calculated Fields & Parameters

- **Attrition Count**:
  ```tableau
  IF [Attrition] = 'Yes' then 1 else 0 end
  ```
- **Attrition Rate**:
  ```tableau
  SUM([Attrition Count]) / SUM([Employee Count])
  ```
- **Active Employee**:
  ```tableau
  SUM([Employee Count]) - SUM([Attrition Count])
  ```
- **Age (bin)** & **Bin Size** parameter: Dynamic age intervals (`min: 2`, `max: 10`, `step: 1`, default `2`).

---

## Key Insights

- **Age Concentration**: Employees aged **25–34** account for **112** of **237** departures (**47.26%** of total attrition), followed by **35–44** (51), **Under 25** (38), **45–54** (25), and **Over 55** (11).
- **Departmental Turnover**: **R&D** (133) and **Sales** (92) drive the majority of attrition compared to **HR** (12).
- **Education Field**: **Life Sciences** (89) and **Medical** (63) represent the largest departure counts, followed by **Marketing** (35), **Technical Degree** (32), **Other** (11), and **Human Resources** (7).

---

## How to Open Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/sakshi-kurhade/hr-analytics-tableau-dashboard.git
   ```
2. Open `HR_Data_Tableau_Project.twb` in **Tableau Desktop** or **Tableau Public**.
3. If prompted for the data source path, select `HR_Data_Tableau_Project.xlsx` from the cloned repository folder.
