# Enterprise-Banking-PowerBI-Dashboard
An enterprise-grade Power BI solution tracking retail banking liquidity, loan exposure, and client acquisition metrics.
Delete any text currently inside that box and paste this complete, tailored project write-up:

Markdown
# Enterprise Banking & Regional Performance Intelligence Dashboard

## 📊 Live Interactive Report
> **[👉 Click Here to View the Live Interactive Report](<iframe title="Enterprise_Banking_Performance_Intelligence" width="600" height="373.5" src="https://app.powerbi.com/view?r=eyJrIjoiOTZjMDllN2QtYmM3ZS00Y2I1LWE3NDItMTgzYWM0MjU2NzNjIiwidCI6IjU3ZWEwYzlhLTk5OTYtNGMwYy04YzViLWJhNWY5YjIyMTRhNyJ9" frameborder="0" allowFullScreen="true"></iframe>)**

## 🏢 Project Overview
Developed an enterprise-grade BI solution for regional banking executives to audit branch liquidity, loan exposure, and customer acquisition metrics across 15 UK branches. This interactive application serves as a strategic tracking matrix to identify capital risks, optimize asset/liability distributions, and monitor cross-selling efficiencies.

## 🧼 Data Engineering & Modeling
- Transformed flat transactional financial logs into an optimized, high-performance **Star Schema** data model.
- Engineered a custom **Dim_Date** calendar table using Power Query M-code to resolve native alphabetical chronological timeline bugs and guarantee uninterrupted time-intelligence analytics.
- Structured strict data validation rules, converting decimal anomalies into true **Whole Numbers** for key performance categories to boost rendering speeds.

## 🔢 Advanced DAX Financial Engines Created
- **Net Liquidity Flow:** `SUM(Fact_Branch_Daily_Balances[Total Deposit Volume]) - SUM(Fact_Branch_Daily_Balances[Total Withdrawal Volume])` *(Isolates branch-level operational cash drain thresholds).*
- **Loan-to-Deposit Ratio (LDR):** `DIVIDE([Total Loans], [Total Deposits], 0)` *(Monitors structural lending risk thresholds and central funding exposure).*
- **Total New Accounts:** `SUM(Fact_Branch_Daily_Balances[New Accounts Opened])` *(Evaluates branch client-acquisition performance).*

## 💡 Key Business Insights Discovered
- **Liquidity Concentration Risk:** Isolated systemic capital exposure in the South, Scotland, and North regions, where active Loan-to-Deposit Ratios climbed drastically past safe industry thresholds to peak at **138.96%**. 
- **Lending Exposure Anomaly:** Uncovered a major operational lending surge in December, where holiday-season loan originations spiked to over **£25M**, completely outpacing regional deposit generation by more than **40%**.
- **Performance Outliers:** Identified the *Metro Central* branch as a hyper-aggressive growth node—securing the highest volume of client acquisitions (**223 accounts**) while simultaneously running an alarming, under-capitalized LDR of **185.11%**.
