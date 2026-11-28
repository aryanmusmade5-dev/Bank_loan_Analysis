<div align="center">

# 🏦 Bank Loan Performance & Risk Intelligence

**An end-to-end data analytics project that turns 38,576 loan records into a single, trusted view of lending growth, repayment performance and credit risk.**

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

[📄 Full Project Report (PDF)](06_documentation/Bank_Loan_Performance_Risk_Intelligence_Aryan_Musmade.pdf) · [📊 Dashboards](#-dashboards) · [🧮 SQL](#-sql-highlights) · [💡 Insights](#-key-insights)

</div>

---

## 📌 At a Glance

| 📄 Loan Applications | 💰 Funded Amount | 💵 Amount Received | 📈 Avg Interest Rate | ⚖️ Avg DTI | ✅ Good Loan Share |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **38,576** | **$435.8M** | **$473.1M** | **12.05%** | **13.33%** | **86.2%** |
| MTD 4,314 · MoM **+6.9%** | MTD $54.0M · MoM **+13.0%** | MTD $58.1M · MoM **+15.8%** | MTD 12.36% · MoM +3.5% | MTD 13.67% · MoM +2.7% | 33,243 loans |

<sub>MTD = December 2021; MoM = December vs November 2021. The source data does not state a currency; US$ is used to match the dashboards.</sub>

### 🔑 Top findings

- 📈 **Lending nearly doubled.** Monthly applications grew **85%** (2,332 → 4,314) and monthly funding grew **116%** ($25.0M → $54.0M) over 2021.
- ✅ **Most of the book is healthy.** 86.2% of loans are Fully Paid or Current, and they have returned **118%** of their principal.
- ⚠️ **Bad loans cost more than their count suggests.** Charged-off loans are 13.8% of loans but **15.0% of funded value**, and they have returned only **57%** of principal, leaving a **$28.2M gap**.
- 🔍 **Price and leverage signal risk.** Charged-off loans average **13.88%** interest vs **11.64%** for Fully Paid, with a higher DTI (14.00% vs 13.17%).
- 🎯 **Demand is concentrated.** Debt consolidation makes up **47.2%** of loans; 60-month loans are **26.8%** of count but **37.3%** of value.

---

## 🎯 Business Problem

Banks earn interest by lending, but they carry the risk that borrowers won't repay. When loan data sits across spreadsheets and reports, **different teams calculate the same KPI in different ways**, and both growth and emerging risk go unnoticed.

This project builds **one consistent, reconciled view** of the loan portfolio to answer:

| # | Business question |
|:-:|---|
| 1 | How many loans were issued, and how is volume trending month to month? |
| 2 | How much principal was funded, and how much has been received back? |
| 3 | What share of the portfolio is performing (Good) vs charged off (Bad)? |
| 4 | How do interest rate and DTI differ across loan statuses? |
| 5 | Which purposes, terms, employment groups, home-ownership types and states drive lending volume? |
| 6 | Do SQL Server, Power BI, Tableau and Excel produce identical KPIs? |

**Stakeholders:** Lending management · Credit risk · Collections · BI / Analytics

---

## 🔄 Project Workflow

```mermaid
flowchart LR
    A[📥 Raw Loan Data<br/>38,576 rows · 24 cols] --> B[🧹 Profile & Clean<br/>Python · Excel]
    B --> C[🧮 KPI Layer<br/>SQL Server · 30+ queries]
    C --> D[✅ Validate<br/>Python & Excel recompute]
    D --> E1[📊 Power BI]
    D --> E2[📊 Tableau]
    D --> E3[📊 Excel]
    E1 & E2 & E3 --> F[🔁 Cross-tool<br/>Reconciliation]
    F --> G[💡 Insights &<br/>Recommendations]
```

| Step | What was done |
|---|---|
| **1. Data understanding** | Reviewed schema, data types, date coverage (Jan–Dec 2021) and field meanings |
| **2. Cleaning & profiling** | Checked nulls, duplicates, text inconsistencies and outliers |
| **3. SQL analysis** | Wrote 30+ SQL Server queries for KPIs, MTD/MoM, loan status, trends and segments |
| **4. Validation** | Recomputed headline metrics independently in Python and Excel |
| **5. Dashboards** | Built Summary, Overview and Details views in Power BI, Tableau and Excel |
| **6. Insights** | Turned patterns into recommendations for lending and credit-risk teams |

---

## 🧰 Tools & Skills

| Tool | Role in project | Skills demonstrated |
|---|---|---|
| **SQL Server** | KPI baseline & single source of truth | Aggregate functions, `CASE WHEN`, `GROUP BY`, date functions (`MONTH`, `DATENAME`), slicer-equivalent filters |
| **Power BI** | Primary interactive report | Power Query, data modelling, DAX measures (MTD / PMTD / MoM), dynamic measure selector, slicers, page navigation |
| **Tableau** | Alternative BI build | Calculated fields, parameters ("Select Measure"), filters, maps, donut charts, dashboard navigation |
| **Excel** | No-BI-tool version | Data cleaning, PivotTables, slicers, filled map, dynamic charts, button navigation |
| **Python** | Profiling & validation | Pandas, missing-value and duplicate checks, date analysis, IQR outlier review |

---

## 🧪 Data Quality

| Check | Result | Status |
|---|---|:---:|
| Rows / columns | 38,576 / 24 | ✅ |
| Duplicate rows | 0 | ✅ |
| Duplicate loan IDs | 0 | ✅ |
| Missing `emp_title` | 1,438 (3.73%), kept as "Not provided" | 🟠 Handled |
| Other columns | No missing values | ✅ |
| `term` text values | Leading spaces | 🟠 Trimmed |
| Outliers (IQR) | Flagged for review, not deleted | 🔵 Reviewed |

> Missing job titles were **retained**, not dropped, so no loan disappears from the totals. Outliers were flagged rather than removed, because a large loan can be valid.

---

## 💡 Key Insights

### 1️⃣ Strong, steady growth, and loans are getting bigger

<p align="center">
  <img src="06_documentation/images/charts/monthly_apps.png" width="48%" alt="Loan applications by month">
  <img src="06_documentation/images/charts/monthly_amounts.png" width="48%" alt="Funded vs received by month">
</p>

- Applications grew in **every month except February**, from **2,332** in January to **4,314** in December (+85%).
- Funding grew faster than volume (**+116%**), so the **average loan size rose 17%**, from $10,734 to $12,513.
- December's interest rate (12.36%) and DTI (13.67%) were both **above the full-year average**, which is worth watching as growth continues.

### 2️⃣ Good loans vs bad loans

<p align="center">
  <img src="06_documentation/images/charts/status_amounts.png" width="48%" alt="Funded vs received by loan status">
  <img src="06_documentation/images/charts/status_rates.png" width="48%" alt="Interest rate and DTI by loan status">
</p>

| Loan status | Applications | Funded | Received | Received / funded | Avg rate | Avg DTI |
|---|---:|---:|---:|---:|---:|---:|
| ✅ Fully Paid | 32,145 | $351.36M | $411.59M | 117.1% | 11.64% | 13.17% |
| 🔵 Current | 1,098 | $18.87M | $24.20M | 128.3% | 15.10% | 14.72% |
| 🔴 Charged Off | 5,333 | $65.53M | $37.28M | **56.9%** | 13.88% | 14.00% |
| **Total** | **38,576** | **$435.76M** | **$473.07M** | **108.6%** | **12.05%** | **13.33%** |

- Charged-off loans are **~10% larger** on average ($12,288 vs $11,137 for good loans), so they weigh more in value than in count.
- About **$28.2M** of charged-off principal had not come back in payments (funded minus received, not a formal accounting loss).
- **Current loans** carry the highest rate (15.10%) and DTI (14.72%) in the portfolio. That makes them a group to monitor, though it doesn't prove they will default.

### 3️⃣ Where the lending is concentrated

<p align="center">
  <img src="06_documentation/images/charts/purpose.png" width="48%" alt="Applications by loan purpose">
  <img src="06_documentation/images/charts/emp.png" width="48%" alt="Applications by employment length">
</p>
<p align="center">
  <img src="06_documentation/images/charts/term_home.png" width="90%" alt="Applications by term and home ownership">
</p>

| Dimension | Finding | Why it matters |
|---|---|---|
| **Purpose** | Debt consolidation = 47.2% of loans and 53.3% of funding | The book is sensitive to household leverage |
| **Term** | 60-month loans = 26.8% of count, 37.3% of value (avg $15,738 vs $9,670) | Longer, larger loans carry more exposure per borrower |
| **Home ownership** | Renters 47.8%, mortgage holders 44.6% (largest avg loan, $12,753) | Mortgage holders lead funded value ($219.3M) |
| **Employment** | 10+ years is the largest group (23.0%); < 1 year is second (11.9%) | Borrowers split between very stable and very new employment |
| **Geography** | California leads with 6,894 loans (17.9%) | Regional concentration risk |

> 📝 Volume shows **where** lending happens, not **where it fails**. The next step is to calculate the charge-off rate within each segment.

---

## 📊 Dashboards

Each tool delivers the same three-page story: **Summary → Overview → Details**.

<details open>
<summary><b>🟡 Power BI</b>: KPI cards with MTD/MoM, Good vs Bad split, dynamic measure selector, loan-level drill-down</summary>
<br>

**Summary**
![Power BI Summary](06_documentation/images/dashboards/pbi_summary.png)

**Overview**
![Power BI Overview](06_documentation/images/dashboards/pbi_overview.png)

**Details**
![Power BI Details](06_documentation/images/dashboards/pbi_details.png)

</details>

<details>
<summary><b>🟠 Tableau</b>: parameter-driven measure selector, state map, term donut, loan-level table</summary>
<br>

**Summary**
![Tableau Summary](06_documentation/images/dashboards/tab_summary.png)

**Overview**
![Tableau Overview](06_documentation/images/dashboards/tab_overview.png)

**Details**
![Tableau Details](06_documentation/images/dashboards/tab_details.png)

</details>

<details>
<summary><b>🟢 Excel</b>: PivotTables, slicers and dynamic charts with no BI tool needed</summary>
<br>

**Summary**
![Excel Summary](06_documentation/images/dashboards/xl_summary.png)

**Overview**
![Excel Overview](06_documentation/images/dashboards/xl_overview.png)

</details>

---

## 🔁 Cross-Tool Reconciliation

A dashboard is only useful if people trust the numbers. Every headline KPI was checked against SQL Server. **All values match** at each tool's display precision.

| KPI | SQL Server | Power BI | Tableau | Excel | |
|---|---:|---:|---:|---:|:-:|
| Total applications | 38,576 | 38.6K | 38.6K | 38.6K | ✅ |
| Total funded amount | $435,757,075 | $435.8M | $435.8M | $435.8M | ✅ |
| Total amount received | $473,070,933 | $473.1M | $473.1M | $473.1M | ✅ |
| Avg interest rate | 12.05% | 12.05% | 12.0% | 12.05% | ✅ |
| Avg DTI | 13.33% | 13.33% | 13.3% | 13.33% | ✅ |
| MTD applications / MoM | 4,314 / +6.9% | 4.3K / 6.9% | 4.3K / 6.9% | 4.3K / 6.9% | ✅ |
| MTD funded / MoM | $53.98M / +13.0% | $54.0M / 13.0% | $54.0M / 13.0% | $54.0M / 13.0% | ✅ |
| MTD received / MoM | $58.07M / +15.8% | $58.1M / 15.8% | $58.1M / 15.8% | $58.1M / 15.8% | ✅ |
| Good / Bad loan % | 86.18% / 13.82% | 86.2% / 13.8% | 86.2% / 13.8% | 86.18% / 13.82% | ✅ |

---

## 🧮 SQL Highlights

<details open>
<summary><b>Good loan percentage</b> (conditional aggregation)</summary>

```sql
SELECT
    (COUNT(CASE WHEN loan_status IN ('Fully Paid', 'Current') THEN id END) * 100.0)
    / COUNT(id) AS Good_Loan_Percentage
FROM bank_loan_data;
-- Result: 86.18
```
</details>

<details>
<summary><b>Loan status performance</b></summary>

```sql
SELECT
    loan_status,
    COUNT(id)            AS Loan_Count,
    SUM(total_payment)   AS Total_Amount_Received,
    SUM(loan_amount)     AS Total_Funded_Amount,
    AVG(int_rate * 100)  AS Interest_Rate,
    AVG(dti * 100)       AS DTI
FROM bank_loan_data
GROUP BY loan_status;
```
</details>

<details>
<summary><b>Monthly trend</b></summary>

```sql
SELECT
    MONTH(issue_date)            AS Month_Number,
    DATENAME(MONTH, issue_date)  AS Month_Name,
    COUNT(id)                    AS Total_Loan_Applications,
    SUM(loan_amount)             AS Total_Funded_Amount,
    SUM(total_payment)           AS Total_Amount_Received
FROM bank_loan_data
GROUP BY MONTH(issue_date), DATENAME(MONTH, issue_date)
ORDER BY MONTH(issue_date);
```
</details>

<details>
<summary><b>🚀 Production-grade upgrade:</b> year-aware MTD vs prior month</summary>

```sql
-- Avoids mixing Decembers from different years once new data is loaded
DECLARE @month_start DATE = '2021-12-01';

SELECT
    COUNT(CASE WHEN issue_date >= @month_start THEN id END) AS MTD_Applications,
    COUNT(CASE WHEN issue_date <  @month_start THEN id END) AS PMTD_Applications
FROM bank_loan_data
WHERE issue_date >= DATEADD(MONTH, -1, @month_start)
  AND issue_date <  DATEADD(MONTH,  1, @month_start);
```
</details>

<details>
<summary><b>🚀 Next analysis:</b> charge-off rate by grade</summary>

```sql
SELECT
    grade,
    COUNT(id) AS Total_Loans,
    SUM(CASE WHEN loan_status = 'Charged Off' THEN 1 ELSE 0 END) AS Charged_Off_Loans,
    100.0 * SUM(CASE WHEN loan_status = 'Charged Off' THEN 1 ELSE 0 END)
          / NULLIF(COUNT(id), 0) AS Charge_Off_Rate_Pct
FROM bank_loan_data
GROUP BY grade
ORDER BY grade;
```
</details>

📂 All 30+ queries with result captures are in [`05_SQL`](05_SQL/).

---

## 🧾 KPI Dictionary

| KPI | SQL logic | Business meaning |
|---|---|---|
| Total Applications | `COUNT(id)` | Number of loans issued |
| Funded Amount | `SUM(loan_amount)` | Principal lent to borrowers |
| Amount Received | `SUM(total_payment)` | Payments collected (principal + interest), not profit |
| Avg Interest Rate | `AVG(int_rate) * 100` | Average price of credit |
| Avg DTI | `AVG(dti) * 100` | Borrower leverage; higher means more stretched |
| Good Loan | `loan_status IN ('Fully Paid', 'Current')` | Repaid or paying on schedule |
| Bad Loan | `loan_status = 'Charged Off'` | Written off as unlikely to be repaid |
| MTD / MoM | Dec 2021 vs Nov 2021 | Latest month and its change on the prior month |

---

## ✅ Recommendations

| # | Recommendation | Evidence | Owner |
|:-:|---|---|---|
| 1 | Make **charge-off rate** a core KPI by grade, rate band, DTI band, term and purpose, with sample size | 13.8% of loans and $28.2M of principal unrecovered | Credit Risk |
| 2 | **Review pricing and approval rules** for high-rate, high-DTI loans | Charged-off: 13.88% rate / 14.00% DTI vs 11.64% / 13.17% for Fully Paid | Underwriting |
| 3 | Put **Current loans on a watch list** with early-delinquency alerts | Highest rate (15.10%) and DTI (14.72%) in the portfolio | Collections |
| 4 | Monitor **60-month and debt-consolidation exposure** against concentration limits | 37.3% and 53.3% of funded value respectively | Portfolio Mgmt |
| 5 | Use **year-aware date logic** and automate KPI reconciliation after each refresh | `MONTH() = 12` would merge Decembers from multiple years | BI / Analytics |

---

## 📁 Repository Structure

```
Bank-Loan-Performance-Risk-Intelligence/
├── 01_Excel/              # Excel dashboard: PivotTables, slicers, charts
├── 02_Power BI/           # Power BI report (.pbix)
├── 03_Python Project/     # Data profiling & validation
├── 04_Tableau/            # Tableau workbook (.twbx)
├── 05_SQL/                # SQL Server queries & results
├── 06_documentation/      # Project report, business docs, images
└── README.md              # Project overview (this file)
```

---

## ⚠️ Scope & Limitations

- **Descriptive** analysis of a historical **2021** dataset, not a live lending system; findings are not causal or predictive.
- **Currency** is not stated in the source; US$ is used to match the dashboards.
- **Good / Bad** are project reporting categories, not regulatory classifications. Current loans still have balances outstanding.
- **Amount received** includes interest, so it is not profit or principal recovery alone.
- **Out of scope:** predictive default modelling, PD / LGD / EAD, profitability and rejected-application analysis.

## 🚀 Next Steps

- [ ] Segment-level **charge-off rates** by grade, sub-grade, rate band and DTI band
- [ ] **Default-prediction baseline** (logistic regression in Python), subject to suitable labels and validation
- [ ] **Automated refresh** with a calendar table and SQL-baseline reconciliation checks

---

## 👨‍💻 About Me

**Aryan Musmade**, Aspiring Data Analyst · Pune, India

I enjoy turning raw data into clear business decisions. This project shows my end-to-end workflow: cleaning and validating data, building a reliable SQL KPI layer, designing dashboards in three BI tools, and communicating insights stakeholders can act on.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/contact-aryanmusmadee)

<div align="center">

⭐ **If you found this project useful, consider giving it a star!**

</div>
