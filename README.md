# HR Dashboard - Power BI

An interactive Power BI report on 22,214 employee records: headcount, attrition, pay and performance.

**The data is practice data and partly synthetic.** Salary, performance, engagement, absence and leaving-reason values were generated for practice. The figures do not describe a real company.

![HR Dashboard](images/overview.jpg)

## Pages

| Page | What it answers |
|---|---|
| **Overview** | How many people work here, and in which departments and locations? |
| **Attrition** | How many people leave, from where, and why? |
| **Pay & Performance** | How do salary, engagement and performance compare across groups? |

![Attrition](images/attrition.jpg)
![Pay and Performance](images/pay-performance.jpg)

## Key figures (as of 26 December 2026)

- **19,284** current employees and **2,930** terminated: a **13.2%** termination rate.
- **86.8%** of leavers left voluntarily. The most common reason is another position (598).
- Auditing (**19.2%**) and Legal (**16.7%**) have the highest termination rates.
- The average salary is **$78.2K**.

## How it is built

- **Power Query:** loads the CSV, sets data types, and adds age group, tenure and hire month/year.
- **Data model:** an `Employees` table with `Department` and `Date` dimensions. `Date` has an active link to the hire date and an inactive link to the termination date.
- **DAX:** headcount, termination rate, voluntary share, averages, and leavers by year (`USERELATIONSHIP`).
- **Report:** three pages with synced Hire Month, Job Role, Hire Year and Department filters.

## How to open it

Download `HR_Dashboard.pbix` and open it in [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (free, Windows). The data is already in the file. The source CSV is not included, so **Refresh** will not work.