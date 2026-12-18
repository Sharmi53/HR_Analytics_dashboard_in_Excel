# HR Attrition & Workforce Analytics Dashboard (Excel)

An interactive Microsoft Excel workbook designed to analyze employee demographics, retention, job satisfaction, and attrition drivers across departments and job roles.

## Key KPIs at a Glance
- **Total Employees:** 1,470
- **Attrition Count:** 237
- **Active Employees:** 1,233
- **Attrition Rate:** 16%
- **Average Age:** ~36.9 (shown unrounded as `36.92380952` on the dashboard card)


## Workbook Structure & Sheet Details

| Sheet Name | Purpose | Key Contents & Notes |
| :--- | :--- | :--- |
| **HR Dashboard** | Executive summary & interactive reporting view | KPI cards, toggle buttons (`Exit dashboard`, `Dashboard mode on`), gender-wise job satisfaction gauge/rating, slicers (Gender, Education, Department, Job Role), and charts (Gender split, Education-wise attrition, Job Role treemap, Department pie chart, Age group bar chart, Marital status breakdown). |
| **Data** | Raw & calculated employee-level dataset | Employee records including `Attrition`, `Business Travel`, `CF_age band`, `CF_attrition label`, `Department`, `Education Field`, `emp no`, `Employee Number`, `Gender`, `Job Role`, `Marital Status`, `Over Time`, `Over18`, `Training Times Last Year`, `Age`, and calculated attrition helper fields (`CF_attrition count`, `CF_attrition counts`, `CF_attrition rate`). Also contains unlabelled/helper columns (`-2`, `0`). |
| **Data Dictionary** | Metadata & business-problem reference | Documents field names, data types, descriptions, examples, use cases, analysis categories, recommended fields, and HR business questions (e.g., overtime impact, compensation, promotion cycles, work-life balance). |
| **Pivot 1** | Aggregation layer | Supporting PivotTable calculations feeding the dashboard summaries and charts. |


## How to Use
1. Download or clone the repository and open the `.xlsx` workbook in Microsoft Excel.
2. Go to the **HR Dashboard** tab.
3. Use the slicers (**Gender**, **Education**, **Department**, **Job Role**) to filter metrics dynamically.
4. Refer to **Data Dictionary** to verify column definitions and business-question mappings before modifying formulas.



  <Elicitation label="Add screenshots markdown" query="How do I embed my three dashboard screenshots cleanly at the top of this README?"/>
</ElicitationsGroup>
