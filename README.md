# Indian Stock Market Analytics Dashboard (2022–2026)

An interactive **Power BI dashboard** analysing the performance, trading activity, sector trends, returns, and risk of a selected basket of 20 Indian listed companies using NSE-derived data from 2022–2026.

> **Academic project note:** The NIFTY-style and SENSEX-style values in this report are custom basket indicators created for this project. They are not official NIFTY 50 or BSE SENSEX index values.

---

## Dashboard Preview

The Power BI report contains three pages. The screenshots below show the current report design and example values; figures can change when slicers or refreshed data change the filter context.

### Page 1 — Market Overview

<img width="1152" height="646" alt="image" src="https://github.com/user-attachments/assets/371e9df2-2717-4599-868f-9c729eba3f48" />


Provides a high-level summary of the selected stock basket.

**KPI cards**
- NIFTY-style Index
- SENSEX-style Index
- Market Capitalisation (₹T)
- Total Volume
- Advances
- Declines

**Visuals and analysis**
- NIFTY-style Index & Trading Volume Trend
- Top 5 Stock Gainers (%)
- Top 5 Stock Losers (%)
- Sector Performance (%)
- Market Capitalisation Distribution (%)
- Top 10 Stocks by Market Capitalisation (₹T)
- Monthly trading-volume trend
- Risk/return comparison

**Key insights shown in the screenshot**
- **Market breadth:** 75% of stocks advanced (15 advances and 5 declines).
- **Top sector:** Banking (+15.76%).
- **Trading volume:** Down 9.26%.
- **Market dominance:** Large-cap companies represented 91.42% of the displayed market-cap distribution.
- **Top gainer:** Maruti Suzuki (+22.93%).
- **Top loser:** Infosys (−6.89%).

### Page 2 — Company & Sector Analysis

<img width="1150" height="649" alt="image" src="https://github.com/user-attachments/assets/6541a3ea-81ed-492a-b2ba-fe86db776b49" />

Enables company-level and sector-level comparisons.

**KPI cards**
- Total Companies
- Total Sectors
- Most Traded Company
- Highest Market Cap Company

**Visuals and analysis**
- Sector-wise Trading Volume
- Company-wise Market Capitalisation (Treemap)
- Sector-wise Price Volatility
- Company Performance Matrix
- Top 10 Companies by Trading Volume
- Company Price Performance (Base 100)

### Page 3 — Investment & Risk Insights

<img width="1150" height="649" alt="image" src="https://github.com/user-attachments/assets/9ff14e3a-2e74-46fd-af3c-5db72fdc4ed0" />

Focuses on returns, consistency, volatility, and risk-adjusted performance.

**KPI cards**
- Average Monthly Return
- Highest Return Stock
- Most Volatile Stock
- Positive Return Months

**Visuals and analysis**
- Monthly Returns & Positive Stocks
- Stock Return Distribution (%)
- Risk vs Return by Company
- Monthly Stock Return Heatmap
- Top 10 Stocks by Return Consistency
- Risk-Adjusted Performance Matrix

---

## Dataset

The project uses a selected basket of **20 companies** and monthly observations from **January 2022 to November 2026**, along with a daily extract.

| File | Description |
|---|---|
| `StockMonthly.xlsx` | Monthly company-level stock observations used by the report |
| `Companies.xlsx` | Company reference information |
| `Calendar.xlsx` | Calendar/date dimension |
| `NSE_Daily_20Companies.xlsx` | Daily stock records for the selected 20 companies |
| `Data_Notes.xlsx` | Dataset notes and field descriptions |

**Data coverage**
- Monthly fact data: 1,180 rows (20 companies × 59 monthly dates).
- Company dimension: 20 companies.
- Calendar dimension: 59 monthly dates.
- Daily extract: 24,260 rows.
- 2026 data is available through the supplied November 2026 extract.

This is a selected-company sample, not a complete representation of every company listed on the NSE.

---

## Data Preparation

Data preparation was performed in **Power Query** within Power BI. Activities included:
- Reviewing source tables and column structures.
- Converting date fields to the Date data type.
- Setting year and month-number fields to Whole Number.
- Checking duplicate Date–Symbol combinations.
- Preparing monthly fact and supporting dimension tables.
- Loading the cleaned tables into the Power BI model.

---

## Data Model

The report uses a star-schema-style model:

| Table | Role |
|---|---|
| `Fact_StockMonthly` | Central fact table containing monthly stock observations and numeric fields |
| `Dim_Company` | Company-level descriptive attributes |
| `Dim_Date` | Date, month, and year attributes |
| `calc` | Disconnected table used to organise DAX measures |

**Relationships**
- `Dim_Company[Symbol]` → `Fact_StockMonthly[Symbol]`
- `Dim_Date[Date]` → `Fact_StockMonthly[Date]`

The dimension tables filter the fact table through the model relationships.

---

## DAX & Analytics

DAX measures support calculations and analysis related to:
- Custom basket index values.
- Market capitalisation and market-cap share.
- Trading volume and volume change.
- Monthly stock returns and basket returns.
- Advances and declines.
- Sector performance and sector volatility.
- Stock-level returns and volatility.
- Highest-return and most-volatile stocks.
- Positive-return months and return consistency.
- Risk-adjusted return.

DAX functions used across the measures include `SUM`, `SUMX`, `DIVIDE`, `DISTINCTCOUNT`, `CALCULATE`, `FILTER`, `RANKX`, and `SELECTEDVALUE`, where applicable. The complete measure definitions are maintained in the Power BI report's `calc` table.

---

## Interactivity & Design

- Slicers for month, sector, company, and market-cap class.
- Cross-filtering between report visuals.
- Reset Filters buttons configured using bookmarks.
- Dark navy and charcoal backgrounds with gold accents.
- KPI cards, bar and line charts, treemaps, tables, scatter plots, and heatmaps.

---

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX
- Microsoft Excel
- GitHub

---

## Repository Structure

```text
indian-stock-market-powerbi/
├── assets/
│   ├── market-overview.jpeg
│   ├── company-sector-analysis.jpeg
│   └── investment-risk-insights.jpeg
├── data/
│   ├── StockMonthly.xlsx
│   ├── Companies.xlsx
│   ├── Calendar.xlsx
│   ├── NSE_Daily_20Companies.xlsx
│   └── Data_Notes.xlsx
├── report/
│   └── Stock Market.pbix
└── README.md
```

---

## Open the Power BI Report

1. Download or clone this repository.
2. Open the `.pbix` file using Power BI Desktop.
3. If Power BI requests updated source paths, point the queries to the corresponding workbooks in the `data/` folder.
4. Refresh the report if required.

To download only the PBIX file from GitHub:
1. Open the repository's `report` folder.
2. Select the `.pbix` file.
3. Choose **Download raw file**.

---

## Limitations & Interpretation

- The NIFTY-style and SENSEX-style measures are project-specific basket indicators, not official exchange indices.
- The analysis covers only the selected 20-company basket.
- Historical market-cap figures may use shares-outstanding values carried forward from the supplied company reference data. Treat historical market capitalisation as an estimate unless independently validated against historical shares outstanding.
- Dashboard values depend on slicer selections and the available source data.
- This project is for academic and analytical demonstration and is **not investment advice**.

## Future Enhancements

- Expand the company universe to include more NSE-listed companies.
- Integrate a validated historical shares-outstanding source.
- Automate periodic data ingestion and refresh.
- Add predictive modelling and back-testing with documented methodology.
- Publish the report through Power BI Service with appropriate access controls.

---

## Topics

`power-bi` · `indian-stock-market` · `nse` · `data-analytics` · `dax` · `power-query` · `financial-dashboard`
