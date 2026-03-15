# 🛒 Online Retail II — End-to-End Data Analytics Project

> **Core Business Question:** *Why is revenue growth flat despite a large customer base?*

---

## 📌 Project Overview

Analysed **1,067,371 e-commerce transactions** from a UK-based wholesale retailer (2009–2011) using Python to uncover the root cause of stagnant revenue growth.

The project spans the full analytics pipeline — raw data to business insight — across 7 structured phases covering data cleaning, feature engineering, revenue trend analysis, customer behaviour, cohort retention, RFM segmentation, and time series forecasting.

**Key Finding:** 40% of customers are Lost or At Risk — the direct cause of a flat 1.04% YoY growth rate. Revenue from VIP and Loyal customers is being cancelled out by churned customers, keeping the business stable but not growing.

---

## 📂 Dataset

| Attribute | Detail |
|-----------|--------|
| **Source** | UCI Machine Learning Repository — Online Retail II |
| **Period** | December 2009 – December 2011 |
| **Raw Shape** | 1,067,371 rows × 8 columns |
| **Clean Shape** | 1,003,214 rows × 16 columns |
| **Business Type** | UK-based B2B wholesale retailer |

Original columns: Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country

---

## 🛠️ Tech Stack

| Tool | Usage |
|------|-------|
| Python 3 | Core language |
| Pandas | Data manipulation and aggregation |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | Data visualisation |
| Statsmodels | Time series decomposition, ADF test, ARIMA, SARIMA |
| Jupyter Notebook | Development environment |

---

## 🔁 Project Structure — 7 Phases

Phase 1 → Data Understanding
Phase 2 → Data Cleaning
Phase 3 → Feature Engineering
Phase 4 → Revenue Trend Analysis
Phase 5 → Customer Behaviour Analysis
Phase 6 → RFM Segmentation
Phase 7 → Time Series Analysis & Forecasting

---

## 📋 Phase 1 — Data Understanding

Explored the raw dataset to identify data quality issues before any cleaning.

Issues Found:
- InvoiceDate stored as object — should be datetime
- Customer ID stored as float64 — should be string (identifier, not a number)
- Customer ID had 24.93% missing values
- Description had 0.41% missing values
- 5,225 duplicate rows detected
- Cancelled orders present — Invoices starting with 'C'
- Invalid prices and quantities — zero and negative values present
- Non-product StockCodes present — e.g. POST, DOT, AMAZONFEE

---

## 🧹 Phase 2 — Data Cleaning

| Step | Action | Rows Removed |
|------|--------|--------------|
| 1 | Convert InvoiceDate to datetime | — |
| 2 | Fill Customer ID nulls → "Unknown" | — |
| 3 | Convert Customer ID float → string | — |
| 4 | Drop null Description rows | 4,328 |
| 5 | Drop duplicate rows | 5,225 |
| 6 | Remove cancelled invoices (C prefix) | 19,811 |
| 7 | Remove rows with Quantity <= 0 | 31,991 |
| 8 | Remove rows with Price <= 0 | 1,413 |
| 9 | Remove non-product StockCodes | 1,389 |

Total rows removed: 64,157 (6% of raw data)

---

## ⚙️ Phase 3 — Feature Engineering

Derived 8 new columns to enable time-based and revenue analysis.

| New Column | Derived From |
|------------|--------------|
| TotalPrice | Quantity × Price |
| Year | InvoiceDate |
| Month | InvoiceDate |
| MonthName | InvoiceDate |
| Day | InvoiceDate |
| Hour | InvoiceDate |
| DayOfWeek | InvoiceDate |
| YearMonth | InvoiceDate |

Final dataset shape: 1,003,214 rows × 16 columns

---

## 📈 Phase 4 — Revenue Trend Analysis

Note: 2009 excluded from trend analysis — only December data available.

Key Results:

| Metric | Value |
|--------|-------|
| Total Revenue (2009–2011) | £19,642,692 |
| 2010 Revenue | £9,373,705 |
| 2011 Revenue | £9,471,248 |
| YoY Growth (2010 → 2011) | +1.04% |
| Peak Month | November (both years) |
| Weakest Month | February (both years) |
| Strongest MoM Recovery | March (+41.6% in 2010, +35.8% in 2011) |
| Biggest MoM Decline | December (-45.8% in 2010, -57.7% in 2011) |
| Peak Sales Days | Tuesday & Thursday |
| Peak Sales Hours | 10 AM – 4 PM |
| UK Market Share | 85.29% |
| Average Order Value | £497.89 |

Business Insights:
- 1.04% YoY growth is a warning signal — UK B2B benchmark is 15–25%. Business is stable but not scaling.
- November peak is driven by bulk pre-Christmas stocking. March marks recovery — best window for planning and marketing.
- No Saturday transactions confirms a pure B2B operation. Promotions should target 10 AM–4 PM weekdays.
- 85% UK concentration creates dependency risk. International expansion should be explored.

---

## 👥 Phase 5 — Customer Behaviour Analysis

Note: Unknown Customer IDs and 2009 data excluded.

Key Results:

| Metric | Value |
|--------|-------|
| Total Unique Customers | 5,763 |
| Top 10 Customer Revenue Share | £2,650,821 (16.17%) |
| Repeat Buyers | 72.2% (4,161 customers) |
| One-Time Buyers | 27.8% (1,602 customers) |
| Best Month 1 Retention | Jan 2010 cohort — 37.2% |
| Weakest Month 1 Retention | Dec 2010 cohort — 9.0% |
| Long-term Retention (Month 3+) | Stabilises at 10–25% |
| Longest Active Cohort | Jan 2010 — 17.1% still buying after 23 months |

Business Insights:
- Revenue is well distributed — top 10 customers contribute only 16.17%. Low concentration risk.
- 72.2% repeat buyers is a strong retention signal for a wholesale business.
- Cohort retention stabilises at 10–25% from Month 3 — a loyal core exists.
- December cohort weakness (9.0%) is driven by holiday bulk orders + Christmas shutdowns, not true churn.
- Retention improving in late 2011 — Sep 2011 cohort at 37.7%, Oct 2011 at 31.2%.

---

## 🎯 Phase 6 — RFM Segmentation

Segment Rules:

| Segment | Recency Score | Frequency Score |
|---------|:---:|:---:|
| VIP | >= 4 | >= 4 |
| Loyal | >= 3 | >= 3 |
| At Risk | <= 2 | >= 3 |
| Lost | <= 2 | <= 2 |
| Needs Attention | All others | — |

Segment Distribution:

| Segment | Customers | % |
|---------|-----------|---|
| Lost | 1,483 | 25.7% |
| VIP | 1,444 | 25.1% |
| Loyal | 1,196 | 20.8% |
| Needs Attention | 822 | 14.3% |
| At Risk | 818 | 14.2% |

Business Insights:
- VIP and Lost are almost equal in size — gaining and losing customers at the same rate.
- 40% of customers are Lost or At Risk — directly explains the flat 1.04% YoY growth.
- 45.9% of customers (VIP + Loyal) are consistently driving revenue and keeping the business stable.
- Revenue from VIP + Loyal is being fully offset by Lost + At Risk churn. This is the root cause answer.

---

## ⏱️ Phase 7 — Time Series Analysis & Forecasting

Key Findings:

| Step | Finding |
|------|---------|
| Raw Plot | November spike and February dip repeating both years — strong seasonality visible |
| Rolling Statistics | Mar–Aug stable and flat; Q4 volatile with wide std band |
| Decomposition | Trend rising slowly (£771K → £805K); seasonality adds ~£500K in November |
| ADF Test | p-value = 0.0045 < 0.05 → Series is stationary; d=0 |
| ACF / PACF | Only Lag 1 significant → ARIMA(1,0,1) selected |
| ARIMA Forecast | Incorrectly predicts rising revenue Dec–Feb — blind to seasonality |
| SARIMA Forecast | Correctly predicts post-November dip |

Final Model: SARIMA(1,0,1)(1,1,1,12)

Business Insights:
- Seasonality is the biggest revenue driver — November adds ~£500K above baseline every year.
- Mar–Aug is the most stable period — best window for business planning and stock preparation.
- ARIMA is not sufficient for seasonal data. SARIMA is the correct model for this dataset.
- Forecast precision limited by only 2 years of data — more history would improve accuracy.

---

## 🔑 Final Answer to the Business Question

Why is revenue growth flat despite a large customer base?

Because 40% of customers are Lost or At Risk.

The VIP and Loyal segments (45.9% of customers) consistently generate revenue — but this is being cancelled out by the 40% who have churned or gone quiet. The business is stable, not growing.

To move from 1% to meaningful double-digit growth:
1. Retain At Risk customers — re-engagement campaigns before they fully churn
2. Win back Lost customers — targeted offers to the 1,483 customers with no recent activity
3. Invest in November preparation — the single highest-leverage revenue window each year
4. Reduce UK concentration — expand internationally to reduce single-market dependency

---

## 👤 Author

Sarvesh Gaikwad
PMS Analyst → Aspiring Data Analyst
Skills: Python · SQL · Excel · Power BI

Dataset source: Daqing Chen, Sai Liang Sain, and Kun Guo — UCI Machine Learning Repository
