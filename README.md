# Service Desk SLA & Operations Analytics Project

An end-to-end **Service Desk Data Analytics** project evaluating SLA compliance, ticket backlog, agent productivity, CSAT scores, and support costs using **Excel / Google Sheets**, **Python (pandas)**, and **Power BI**.

## Project Files
- **`Service_Desk_Dashboard_Akash (1).xlsx`** — Data cleaning, SLA KPI summary, Dynamic Issue Analysis, Pivot Dashboard with slicers, conditional formatting, and Agent Exception Report.
- **`Service_Desk_Python_Akash.ipynb`** — Python (Google Colab) notebook for data cleaning, multi-sheet merging (`2,222` tickets across 6 sheets), team KPI aggregation, and breach/CSAT analysis.
- **`SLA_Team_Summary (1).csv`** — Exported team-wise summary table generated from Python.
- **`Service_Desk_Dashboard.pbix`** — Interactive Power BI dashboard visualizing Service Desk operations.

## Key Team Performance Summary
| Team | Total Tickets | Closed Tickets | Backlog | Response SLA % | Resolution SLA % | Reopen Rate % | Escalation Rate % | Avg CSAT | Support Cost | Cost / Closed Ticket |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Applications** | 653 | 569 | 84 | 52.22% | 45.23% | 8.42% | 7.81% | 3.97 | 4,131,969.22 | 7,261.81 |
| **Infrastructure** | 666 | 591 | 75 | 48.34% | 46.19% | 6.46% | 9.01% | 3.90 | 4,533,607.11 | 7,671.08 |
| **Security** | 430 | 388 | 42 | 51.64% | 43.04% | 6.98% | 8.84% | 3.84 | 2,522,672.25 | 6,501.73 |
| **Service Desk** | 473 | 425 | 48 | 52.23% | 43.53% | 7.82% | 9.09% | 3.97 | 2,969,604.69 | 6,987.31 |

## Key Insights from Python Analysis
- **Top 5 Categories by Resolution SLA Breach Count:**
  1. Hardware (84 breaches)
  2. Network (82 breaches)
  3. Server (55 breaches)
  4. Email & Collaboration (44 breaches)
  5. Endpoint (44 breaches)
- **Low-Performing High-Volume Clients (>20 tickets & Avg CSAT < 3.5):** None found in the current dataset.

## Tools & Skills Used
- **Excel / Google Sheets:** `XLOOKUP`, `COUNTIFS`, `AVERAGEIFS`, Pivot Tables, Slicers, Conditional Formatting
- **Python:** `pandas`, `numpy` (Google Colab)
- **BI & Visualization:** Power BI

## Author
**Akash Acharya**
