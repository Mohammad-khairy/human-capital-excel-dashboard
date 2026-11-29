# RWAFED | Human Capital Analytics Dashboard

![Human Capital Analytics header](header.svg)

![Microsoft Excel](https://img.shields.io/badge/Microsoft%20Excel-7a1030?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-e8c39a?style=for-the-badge)
![Pivot Table](https://img.shields.io/badge/Pivot%20Table-f2e2cd?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-3d0817?style=for-the-badge)
![Slicers](https://img.shields.io/badge/Interactive%20Slicers-f2e2cd?style=for-the-badge)
![HR%20Analytics](https://img.shields.io/badge/HR%20Analytics-3d0817?style=for-the-badge)

## The project

A workforce analytics dashboard built in Excel for RWAFED, turning a raw HR roster into the answers a leadership team asks for: What does our salary bill look like and who earns it? How experienced is the workforce, role by role? And who are we actually hiring, by education and by city? Two pages, one story:

- **$1,317,162** total salary across the company
- **15 years** average employee experience
- **3 regions** covered (Alexandria, Cairo, Tanta)
- **52** average employee age
- **82 employees** across 13 distinct roles

## At a glance

<div align="center">
  <img src="insights.svg" alt="Headline metrics and chart" width="100%"/>
</div>

## The dashboard in motion

<div align="center">
  <img src="demo.gif" alt="Animated dashboard walkthrough" width="100%"/>
</div>

*An animated pass through every page - each one is broken down in detail below.*

## The dashboard, page by page

### 1. Compensation & Experience — who earns what, and how seasoned they are

![Compensation & Experience page](page-compensation.jpg)

The opening page anchors on the four headline KPIs (total salary, average experience, region count, average age), then breaks compensation down from three angles:

- **Top 5 jobs by salary** — Sales reps dominate the payroll at **$475,170** combined, nearly triple the next role: Products Marketing Coordinator **$175,789**, Accountant **$113,247**, Recruitment Specialist **$107,995** and Software Developer **$87,168**.
- **Top 5 jobs by average age** — the oldest benches sit in management: Marketing Manager **60**, Accountant **56**, Products Marketing Coordinator **54**, Financial Manager **53** and Recruitment Specialist **53**.
- **Average experience by job** — the full 13-role league table, from Sales Manager at **25 years** down to IT Manager, Financial Manager and Accountant at **12** — a quick read on where deep expertise lives and where succession risk hides.

Job and year slicers on the left re-slice every visual in one click.

### 2. Workforce Composition — education, location and headcount

![Workforce Composition page](page-workforce.jpg)

The second page profiles the workforce itself:

- **Headcount by education level** — Bachelor's degree holders make up **56%** of staff, Diploma holders **39%**, Master's **5%**.
- **Employee distribution by city** — an even split between the two biggest hubs: Alexandria **10**, Cairo **10**, with Tanta at **8**.
- **Employee count by role** — Sales reps are the largest team at **24**, followed by Products Marketing Coordinators (**12**), Recruitment Specialists (**10**) and Accountants (**9**); five leadership roles (IT, HR, Financial, Sales and Marketing Managers) carry a single head each.
- **Top 5 workforce experience profiles** — the longest-tenured people by ID and role, led by a Software Developer with **44 years** of experience — the kind of institutional knowledge worth flagging in a retention plan.

Education and location slicers let an HR manager isolate any segment instantly.

## How it was built

- **Microsoft Excel** end to end: data cleaning and shaping in **Power Query**, **DAX** measures, **Pivot Table** modeling, KPI cards, and interactive slicers (job, year, education, location) wired across both pages
- Custom maroon-and-cream visual identity matched to the RWAFED brand
- Bilingual (Arabic/English) labels for the client's team

## Files

- `page-compensation.jpg` — Compensation & Experience dashboard page
- `page-workforce.jpg` — Workforce Composition dashboard page
- `header.svg` — animated header used in this README
