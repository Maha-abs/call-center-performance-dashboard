# call-center-performance-dashboard-POWER BI
# 📞 Call Center Performance Dashboard (Power BI)

## Overview
An interactive Power BI dashboard analyzing 4 years (2018–2021) of call center operations data. The goal was to evaluate service quality and identify performance gaps across **sites, employees, and managers** — helping leadership understand where wait times and SLA compliance needed improvement.

## Business Questions Answered
- How does **average wait time** vary by office/site, employee, and manager?
- What percentage of calls meet the **SLA (Service Level Agreement) compliance** target?
- How many calls are **abandoned**, and how does this relate to wait time?
- What is the **average call volume** and **call duration** per site/team?
- How do **call charges** differ by call type (Sales, Billing, etc.) and change year over year?

## Data
| File | Description |
|---|---|
| `data/Call_Center_Data_2018–2021` | Raw call logs: timestamp, call type, employee ID, duration, wait time, abandonment flag |
| `data/Lookup_Tables.xlsx` | Employee, site, manager, and call-type reference tables |
| `data/Call_Charges.xlsx` | Per-minute charge rates by call type and year |

## Dashboard Pages
1. **Wait Time by Office** — compares average wait time and call volume across sites
2. **Wait Time by Employee** — identifies top/bottom performing agents
3. **Wait Time by Manager** — team-level performance and SLA compliance overview

## Key Metrics (DAX Measures)
- `SLA Compliance` — share of calls answered within the target wait time
- `Average Calls` — average call volume per period
- Average wait time, call duration, and abandonment rate

## Tools Used
`Power BI Desktop` · `Power Query` · `DAX` · `Data Modeling`

## How to View
Open `Power_bi_call.pbix` in [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/downloads) (free) to explore the interactive report.

---
*Project completed as part of a Data Analyst training program (2023–2024).*
