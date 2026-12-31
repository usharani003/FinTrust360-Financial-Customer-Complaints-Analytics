# FinTrust 360 – Financial Customer Complaints & Response Analytics

**Author:** Usha Rani Villa — Junior Operations Data Analyst (Data Analytics Internship, Tekloomy (OPC) Private Limited)  
**Completed:** November 2026 *(Internship: October 21, 2026 – November 18, 2026)*  
**Tools Used:** Microsoft Excel · MySQL (SQLyog) · Power BI Desktop  
**Dataset Window:** October 1, 2025 – October 15, 2026 (`4,975` validated records)

---

## Project Overview
This capstone project delivers an end-to-end customer complaint and SLA response analytics solution for **FinTrust 360**. Raw complaint records (`5,000` rows × `14` columns) were audited and cleaned in **Microsoft Excel**, analyzed via relational queries in **MySQL**, visualized in an interactive **Power BI** report, and translated into operational recommendations.

---

## Interactive Power BI Dashboard
![FinTrust 360 Power BI Dashboard](ScreenShots/FinTrust360_Dashboard.png)
*Dashboard highlights: `4,975` total complaints (`4,665` Closed / `310` Open), `90.08%` timely response rate, `8.76` average response days, monthly trend (`Oct 2025 – Oct 2026`), product distribution, top 10 issues, and partner SLA comparison with interactive **Date Received**, **Company Name**, and **Financial Product** slicers.*

---

## Repository Structure
```text
├── data/
│   ├── lecture-file.csv                  # Raw input dataset (5,000 rows)
│   └── FinTrust360_Cleaned_Data.xlsx     # Workbook with Raw_Data, Cleaned_Data & Cleaning_Log tabs
├── sql/
│   └── complaint_analysis.sql            # Database schema, LOAD DATA script & 8 analytical queries
├── powerbi/
│   └── FinTrust360_Dashboard.pbix        # Interactive Power BI report (#F8FAFC theme)
├── screenshots/
│   ├── powerbi_dashboard.png             # Final Power BI report view
│   └── sql_query_results/                # Verification screenshots of all 8 SQL queries
├── FinTrust360_Analysis_Report.pdf       # Executive report with findings, caveats & recommendations
└── README.md                             # Project documentation
```

---

## Methodology & Workflow

### 1. Data Cleaning & Validation (Microsoft Excel)
* **Deduplication:** Removed `25` exact duplicate `complaint_id` rows (`5,000 → 4,975` unique records).
* **Standardization:** Applied `INDEX/MATCH`, `TRIM`, `PROPER`, and `SUBSTITUTE` to normalize `~4,300` case variants and `26` spacing errors in `financial_product` (6 clean categories) and `17` variants in `submission_channel` (4 channels: Web, Phone, Mail, Referral).
* **Missing Location Handling:** Imputed `49` blank `state` cells as `"Unknown"`.
* **Date & Logic Audit:** Converted text dates (`DD-MM-YYYY`) into valid ISO dates, engineered `response_days` (`=IF(J2="","",J2-B2)`), and verified `0` date inversions or status mismatches in the `Cleaning_Log` tab.

### 2. SQL Complaint Analysis (MySQL / SQLyog)
* Created the `fintrust360` schema and loaded the cleaned records via `LOAD DATA LOCAL INFILE`.
* Executed `8` SQL queries (`complaint_analysis.sql`) examining total vs. open/closed status, monthly volume trends, product distribution, top reported issues, company volume, state breakdown, timely-response percentages (excluding open complaints), and average response time (`DATEDIFF`).

<details>
<summary><strong>Click to View SQL Query Result Screenshots </strong></summary>
<br>

### 1. Sample SQL Analysis Output (Timely Response Percentage by Company)
![Query 7 - Timely Response Rate](ScreenShots/sql_query_results/07_timely_response_rate.png)


</details>

### 3. Interactive Customer Experience Report (Power BI)
* Built custom DAX measures (`Total Complaints`, `Open Complaints`, `Closed Complaints`, `Timely %`, `Avg Response Days`) using `DIVIDE` and `CALCULATE`, excluding open complaints from SLA metrics.
* Designed a single-page dashboard featuring `5` KPI cards, `3` interactive slicers (**Date Received**, **Company Name**, **Financial Product**), a `13-month` trend line, product bar chart, `Top N = 10` complaint issues chart, and company timely-response column chart.

---

## Key Findings & Responsible Interpretation
* **Total & Status Breakdown:** `4,975` unique complaints (`4,665` Closed / `93.77%`; `310` Open / `6.23%`).
* **Top Products (`63.34%` of Volume):** Credit Card (`1,191` / `23.94%`), Checking or Savings Account (`1,054` / `21.19%`), and Credit Reporting (`906` / `18.21%`).
* **Top Issues:** Unexpected fees (`545` cases; `10.95%`), Account access (`337` cases; `6.77%`), and Fraudulent charges (`307` cases; `6.17%`).
* **Monthly Trend:** Steady intake (`352–433` complaints/month across the 12 full months); October 2026 (`212`) reflects partial capture through October 15.
* **SLA Performance:** `90.08%` overall timely response rate and `8.76` days average resolution across closed cases, with **Atlas Consumer Finance** (`81.80%`) and **Cedar Finance** (`81.91%`) trailing peers (`90.97%–94.14%`).
* **Analytical Caveats:** Higher raw complaint counts do not automatically indicate poorer performance due to differences in institution size, and a timely response measures operational speed rather than customer satisfaction.
