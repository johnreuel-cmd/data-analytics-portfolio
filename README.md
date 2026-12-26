# <Your Name> | Data & Analytics Portfolio

BI Developer / Data Analyst focused on SQL Server, dimensional modeling, Power BI and DAX, and turning data into decisions.

📍 <City, Country> · 📧 <email> · 🔗 [LinkedIn](<url>)

**Toolkit:** SQL Server · Power BI (PBIP/TMDL) · DAX · Power Query · Data Modeling · Data Validation · Python

---

## Projects

### 1. Workforce Economics: Hiring & Retention Triage
*SQL Server · Power BI · DAX · Data Modeling · Data Validation*

[![Dashboard preview](https://github.com/johnreuel-cmd/northstar_workforce_economics/blob/main/documentation/dashboard_preview/p1_summary.png?raw=true)](https://github.com/johnreuel-cmd/northstar_workforce_economics)

**The question:** *Should each department hire faster, retain harder, do both, or hold?*

Vacancy backlogs and attrition are usually reviewed separately, so leaders can't compare what each one costs. This project puts both on one modeled-cost view and turns it into a rule-based verdict for every department.

**What I built**
- **SQL layer:** a 16-table warehouse (`gold`) loaded into a 9-table reporting mart (`rpt`) with transactional loads and 31 foreign keys.
- **Validation:** 10 automated SQL quality gates covering row counts, keys, referential integrity and business logic.
- **Semantic model:** a star-schema model with 14 single-direction relationships and 82 documented DAX measures.
- **Decision engine:** a verdict per department (*Hire / Retain / Both / Hold*) driven by configurable thresholds, plus recommended actions by role and site.
- **Governance:** an in-report definitions page, KPI documentation and privacy guards for small groups.

**Headline result (synthetic data):** ₱42.7M of modeled exposure (₱23.3M vacancy cost, ₱19.4M replacement cost) across 58 seats short, concentrated in 5 of 32 roles.

📂 [View repository](https://github.com/johnreuel-cmd/northstar_workforce_economics) · 📄 [KPI definitions](https://github.com/johnreuel-cmd/northstar_workforce_economics/blob/main/documentation/requirements/kpi_definitions.md)

> *Data is fully synthetic. No real employee or client records are used.*

---

### 2. <Next Project Name> *(coming soon)*
<!-- Copy the Project 1 block: one-line question, 4–5 bullets, one result, links. -->

---

## About
<Two sentences: your background, what you're looking for, and what you enjoy building.>
