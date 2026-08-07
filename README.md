# LexEuropa Legal Operations Performance Dashboard

## Project Overview

This project presents an interactive Power BI report built for the **FP20 Analytics ZoomCharts Challenge 39**, focused on **legal operations performance analytics**. The dashboard helps partners and management at LexEuropa Legal Group understand **firm profitability, risk-adjusted case pricing, lawyer workload, and client value**.

The report is built around two findings that shape its structure throughout: **Case Complexity and Risk Score use identical four-tier banding** in this dataset and are treated as a single dimension rather than two, and **lawyer billable hours cannot be reliably summed to an annual total** — doing so produces figures like 8,010 hours a year per lawyer, which is physically impossible. Workload throughout the dashboard is measured using per-case averages and a composite Workload Index instead.

---

## Dataset Description

The dataset is a case-and-lawyer-level legal operations extract spanning **2024–2026** (3 years), covering case records, lawyer profiles, client accounts, office locations, financial performance, case outcomes, risk scoring, and client satisfaction.

### Key Characteristics

- **Granularity:** One record per case (Fact_Cases), with Lawyer, Client, Office, and Date as supporting dimension tables
- **Scope:** 15,000 cases, 200 lawyers, 800 clients, 15 offices, 10 practice areas
- **Data Type:** Historical, static extract — not a live feed

### Core Attributes

- Case status, outcome, complexity, practice area, priority
- Lawyer seniority, department, years of experience, employment status
- Client industry, region, company size, strategic account flag
- Revenue, internal cost, profit, margin, risk score, client satisfaction score, billable/non-billable hours

---

## Dashboard Objectives

The dashboard was designed to answer the challenge brief's core questions:

- Which practice areas and offices generate the highest revenue and profit?
- How do case outcomes vary across departments and lawyers?
- Which lawyers carry the highest workload, and how does it relate to seniority?
- How do risk, complexity, and duration impact profitability?
- Which clients and practice areas contribute the most value?
- How does client satisfaction relate to case performance?

---

## Dashboard Structure

The dashboard consists of **five pages**.

### Page 1 — Executive Overview

**Analytical Focus:** *How is firm performance trending, company-wide?*

- Revenue, profit, margin, and case volume by year, shown as a matrix rather than standalone cards to keep YoY % measures safe from blank-filter-context errors
- Revenue by office (ZoomCharts Map), with the flagged headquarters office called out directly — it isn't the top earner
- Revenue by practice area (ZoomCharts Drill Down Donut PRO)
- Revenue trend by year, drillable to quarter (ZoomCharts Timeline PRO)

### Page 2 — Risk, Complexity & Profitability

**Analytical Focus:** *Does the firm price risk correctly, or just absorb it?*

- Risk Score vs. Profit Margin (ZoomCharts Scatter PRO), the dashboard's central finding — a 0.70 correlation showing higher-risk cases are priced at a premium, not gambled on
- Risk tier breakdown (cases, average margin, win rate)
- Average case duration by risk tier

### Page 3 — Lawyer Workload & Seniority

**Analytical Focus:** *Who is carrying the workload, and does it show up in outcomes?*

- Seniority tier cards — caseload per year and average hours per case, kept as separate figures rather than multiplied into an annual total
- Win rate by seniority, and implied hourly rate by seniority
- Lawyer leaderboard by revenue, top and bottom performers

### Page 4 — Client Portfolio & Satisfaction

**Analytical Focus:** *Which clients and regions drive value, and what actually drives satisfaction?*

- Revenue by client region
- Strategic vs. standard client comparison (revenue per case)
- Client satisfaction by case outcome — the dominant driver of satisfaction in this data
- Top clients by revenue

### Page 5 — Case Explorer

**Analytical Focus:** *Full case-level detail, filtered any way the user wants.*

- Multi-select slicers — Year, Practice Area, Office, Risk Level, Outcome, and Status, usable in any combination
- KPI strip and dynamic subtitle reflecting the exact combination currently selected
- Full case-level detail table, reachable from direct navigation rather than drill-through, so it behaves identically no matter how a user arrives on it

---

## Key Metrics and Logic

- **Risk Level / Case Complexity** — verified as identical four-tier bands (Low, Medium, High, Critical) across the full dataset. Built and displayed as one dimension; treating them as independent would double-count the same signal.

- **Lawyer Workload** — deliberately *not* measured as summed annual billable hours. Per-lawyer caseload (25–27 cases/year for non-Partners) multiplied by per-case hours produces annual totals exceeding what's physically possible. Workload is instead shown as average hours per case and the Workload Index, kept separate.

- **YoY % measures** — require an explicit Year filter to compute correctly; shown by default in a Year-on-rows matrix rather than a card, since a card with no date context silently blends the full multi-year range instead of comparing adjacent years.

- **Win Rate** — largely unrelated to case risk or complexity (correlation ≈ 0.03); the real driver of win rate is lawyer seniority, which rises consistently from Associate to Partner.

- **Client Satisfaction** — driven almost entirely by case outcome (Won vs. Lost); industry, company size, and client tenure each move it by under half a point and were excluded as chart drivers.

- **Revenue in the risk scatter** — not encoded as bubble size. Average case revenue scales in lockstep with risk tier, so it adds no information beyond what tier already shows.

---

## How to Use the Dashboard

1. Start on **Page 1** for company-wide revenue, profit, and trend
2. Move to **Page 2** for the risk-profitability relationship — the dashboard's strongest finding
3. Use **Page 3** to review lawyer workload and win rate by seniority
4. Use **Page 4** for client value, concentration, and satisfaction drivers
5. Use **Page 5**'s slicers to explore raw case-level records behind any number on Pages 1–4
6. Click any info button for data caveats and methodology notes specific to that page

---

## Assumptions and Limitations

- Revenue is capped at exactly €4,000,000 on 52 of 15,000 cases (0.35%) — a data-generation ceiling, not a real business pattern
- Some cases with "Court Proceedings" status already carry a final Won/Lost outcome despite having no recorded close date — a data inconsistency present in the source extract
- Outstanding Balance is not zero on Closed cases (average €4,374) — closed status does not imply full collection in this dataset
- Lawyer-to-case assignment does not respect department/practice-area alignment (88.9% mismatch, consistent with random assignment) — no specialist-lawyer performance story is supported by this data
- Some lawyer subgroups are too small for robust conclusions (Non-binary: 3, Contract: 9, Part-Time: 16 lawyers) and are excluded from headline findings for that reason
- Dataset is a static extract covering 2024–2026; the dashboard does not reflect activity outside that range

---

## Power BI Report Access

* [Click to download Power BI file](/FP20%20July%202026%20Power%20BI%20Representation.pbix)

---

## Tools Used

- Microsoft Power BI
- DAX
- ZoomCharts Drill Down PRO visuals (Map, Scatter PRO, Drill Down Donut PRO, Timeline PRO)

---

##  Author

**Doobem**  
Data Analyst  

- LinkedIn: [doobemoguzie](https://www.linkedin.com/in/prosper-oguzie-54a706336) 
- GitHub: [Doobemoguzie](https://github.com/Doobemoguzie)
- Contact: [Prosperoguzie379@gmail.com](prosperoguzie379@gmail.com)
