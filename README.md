# Data Analytics Portfolio

**John Reuel Mangoba** · Business Intelligence & Data Analytics  
Building decision-ready SQL data models and Power BI reporting systems focused on financial impact, data integrity, and operational triage.

**Core Stack:** `SQL Server (T-SQL)` · `Power BI (DAX, TMDL / PBIP)` · `Data Modeling` · `Excel (Power Query, VBA)`  
**Links:** [LinkedIn](https://linkedin.com/in/your-profile) · [Email](mailto:your.email@example.com) · [Resume](link-to-resume)

---

## Featured Projects

### 1. Workforce Economics: Hiring & Retention Triage

*An executive decision-support system built to guide budget allocation between hiring and retention using hard financial exposure instead of headcount volume alone.*

![Workforce Economics Summary Page]([link-to-summary-screenshot.png](https://github.com/johnreuel-cmd/northstar-workforce-economics/blob/main/documentation/dashboard_preview/p1_summary.png))

**The Business Problem**  
When attrition rises and open roles stall, leadership defaults to blanket pay increases or unfocused recruiting sprints. This project answers a sharper question: **where does the next peso of budget buy the most impact—retaining at-risk talent or accelerating recruiting—and which departments actually warrant action?**

**Executive Takeaways**
* **Quantifies Financial Exposure:** Measures trailing 12-month workforce exposure (**₱42.7M**) by combining active vacancy cash burn with regrettable-exit replacement costs, separating hard cash spend from ramp-up productivity loss.
* **Automates Triage Verdicts:** Routes every department into an action verdict (**Hire**, **Retain**, **Both**, **Targeted Retention**, or **Hold**) using SQL-managed business thresholds—distinguishing broad pay/career attrition (Engineering) from localized site spikes (Cebu Operations at 10.7%) and recruiting intake gaps (uncovered seats and SLA backlogs).
* **Prioritizes Spend:** Surfaces the handful of roles carrying half of total financial exposure so leaders fix root causes—pay alignment, localized manager coaching, or requisition intake—rather than funding blanket interventions.

**Technical Highlights**
* **SQL Server (`T-SQL`):** Transformed 16 relational HR and ATS tables (58K+ monthly employee snapshots) into a privacy-safe 9-table reporting star schema, protected by transactional reloads and 10 post-load SQL validation gates (`G1`–`G10`) enforcing headcount conservation, exit linkage, and cost reconciliation.
* **Power BI (`DAX` · `PBIP` / `TMDL`):** 4-page executive report powered by **82 DAX measures** reconciling monthly headcount plans with weekly vacancy snapshots, driven by a configurable SQL threshold table (`cfg_threshold`), small-cell privacy suppression (`*` / `n < 5`), and dynamic SVG verdict pills.

**Explore:** [Full Repository →](https://github.com/your-username/your-repo) · [SQL Schema & Data Flow](https://github.com/your-username/your-repo/blob/main/documentation/architecture/data_flow.md) · [Static Dashboard Preview (PDF)](https://github.com/your-username/your-repo/tree/main/documentation/dashboard_preview)

<!-- Add Project 2 below using the same structure -->

---

## Contact

Open to remote and Philippines-based roles in **Business Intelligence, Power BI Development, and SQL Data Analytics**.  
[LinkedIn](https://linkedin.com/in/your-profile) · [GitHub](https://github.com/your-username) · [Email](mailto:your.email@example.com)
