# HR Attrition Analysis in SQL

> **Which employees are most likely to leave a company?**
> Six business questions, answered with MySQL.

After finishing a SQL course, I wanted to test myself on something closer to real work than course exercises. I picked an HR dataset and set one goal: find out who leaves, and what they have in common. I wrote the queries myself, got stuck a few times, fixed my mistakes, and kept going. This repo is the result.

## Tools

![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)

**SQL skills used:** `GROUP BY`, `ORDER BY`, `COUNT`, `SUM`, `AVG`, `ROUND`, `CASE WHEN` (to count leavers and to build my own age groups), and percentage calculations.

## The data

[IBM HR Analytics Employee Attrition dataset](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) from Kaggle.

- 1,470 employees, 35 columns
- One row per employee: age, department, job role, monthly income, overtime, job satisfaction, and whether they left
- Fictional data created by IBM data scientists, so no real people are involved
- Stored in this repo as `data/data.csv`

## Questions and findings

| # | Question | Query | Finding |
|---|----------|-------|---------|
| 1 | What share of employees left overall? | [`01_overall_attrition_rate.sql`](queries/01_overall_attrition_rate.sql) | 446 of 1,470 employees left (30.34%%) |
| 2 | Which departments lose the most people? | [`02_attrition_by_department.sql`](queries/02_attrition_by_department.sql) | Sales Department has the highest rate (20.63%), Research & Development Department the lowest (13.84%) |
| 3 | How much does each job role earn on average? | [`03_income_by_job_role.sql`](queries/03_income_by_job_role.sql) | Manager job role earns the most (17181.68 on average) |
| 4 | Do people who work overtime leave more often? | [`04_attrition_by_overtime.sql`](queries/04_attrition_by_overtime.sql) | With overtime: 30.53% left. Without: 10.44% left |
| 5 | Which age groups leave the most? | [`05_attrition_by_age_group.sql`](queries/05_attrition_by_age_group.sql) | 18-29 age group has the highest rate (27.91%), 40-49 the lowest (9.74%) |
| 6 | Is job satisfaction linked to leaving? | [`06_attrition_by_job_satisfaction.sql`](queries/06_attrition_by_job_satisfaction.sql) | Satisfaction 1: 22.84% left. Satisfaction 4: 11.33% left |

### How to read these results

These numbers show **patterns, not causes**. If people who work overtime leave more often, that doesn't prove overtime is the reason. It's a good place to look next. The data is also fictional, so I wouldn't take the exact figures too seriously. What matters here is the method.

## A problem I ran into

When I imported the CSV, MySQL named the first column `ï»¿Age` instead of `Age`. The file starts with a hidden character (a byte order mark), and the import picked it up as part of the name. I fixed it by renaming the column:

```sql
ALTER TABLE employee_attrition RENAME COLUMN `ï»¿Age` TO Age;
```

If you import the same file and see the strange name, run the same line.

## Run it yourself

1. Install MySQL and MySQL Workbench.
2. Create the database:
   ```sql
   CREATE DATABASE hr_analysis;
   ```
3. In Workbench, right-click **Tables** under `hr_analysis`, choose **Table Data Import Wizard**, and import `data/data.csv` into a new table called `employee_attrition`.
4. Check the first column name and rename it to `Age` if needed (see above).
5. Run `queries/00_data_check.sql` first, then the other files in order.

## Project structure

```
hr-attrition-sql-analysis/
├── README.md
├── data/
│   └── data.csv
└── queries/
    ├── 00_data_check.sql
    ├── 01_overall_attrition_rate.sql
    ├── 02_attrition_by_department.sql
    ├── 03_income_by_job_role.sql
    ├── 04_attrition_by_overtime.sql
    ├── 05_attrition_by_age_group.sql
    └── 06_attrition_by_job_satisfaction.sql
```

## What I learned

The hardest part wasn't the syntax, it was **thinking in groups**. Once I understood that `GROUP BY` sorts rows into piles and that `SUM(CASE WHEN ...)` counts inside each pile, most questions followed the same pattern.

I also learned to **check my own results**. For example, the group totals must add up to 1,470. That habit caught several wrong queries that ran without any error.

## Author

SALAHDDINE DKAKI - [LinkedIn](https://www.linkedin.com/in/salahddinedkaki/) · [GitHub](https://github.com/SALAHDDINEDKAKI)
