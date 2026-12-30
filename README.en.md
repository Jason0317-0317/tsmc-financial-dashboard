English | [中文](README.md)

# TSMC (2330) Financial Dashboard

A single-page financial dashboard built in Power BI. It pulls data from the FinMind API and brings monthly revenue, share price and valuation, quarterly financial statements and annual performance onto one page. The left-hand menu switches between 9 views.

The report interface is in Chinese. The table under [Report contents](#report-contents) explains each view in English.

![Monthly revenue view](images/01-monthly-revenue.jpg)

## Questions this report answers

- How fast is revenue growing, and has growth slowed recently?
- Does the growth show up in gross margin, operating margin and EPS?
- Are the balance sheet and cash flow healthy?
- Are dividends keeping pace with earnings growth?

## Findings

Data as of December 30, 2026. Financial statements run through Q3 2026 and monthly revenue through November 2026.

- **Revenue growth:** 2025 revenue was NT$3.81 trillion, up 31.6% year over year. Cumulative revenue for the first 11 months of 2026 was up 45.3%.
- **Earnings grew faster than revenue:** 2025 EPS was NT$66.26, up 46.4%. Quarterly gross margin rose from 53.1% in Q1 2024 to 66.4% in Q3 2026.
- **More cash:** Cash and cash equivalents grew from NT$1.70 trillion in Q1 2024 to NT$3.62 trillion in Q3 2026. Over the same period, the debt ratio (total liabilities / total assets) fell from about 37% to about 30%.
- **Higher dividends, lower payout ratio:** Cash dividends per share rose from NT$9.5 for 2019 to NT$22 for 2025, while the payout ratio fell from 71.3% to 33.2%.

## Report contents

Views are grouped by how often the data is published: monthly, quarterly or annually.

| Group | View | Contents |
|---|---|---|
| Monthly | Revenue (營收) | Monthly revenue, year-over-year and month-over-month growth, cumulative year-over-year growth |
| Monthly | Price and valuation (股價與評價) | Month-end closing price, P/E, P/B, cash dividend yield |
| Quarterly | Profitability and EPS (獲利與 EPS) | Revenue and profit, margins and expense ratio, quarterly EPS, ROE and ROA |
| Quarterly | Balance sheet (資產負債) | Asset mix, funding sources, debt ratio, current and quick ratios |
| Quarterly | Cash flow (現金流量) | Operating, investing and financing cash flow, free cash flow, capital expenditure, turnover days |
| Quarterly | Three statement detail views (損益表／資產負債表／現金流量表明細) | Line items from the income statement, balance sheet and cash flow statement |
| Annual | Annual overview (年度總覽) | Annual revenue, EPS, gross, operating and net margins, cash dividends, payout ratio |

<details>
<summary>Show screenshots of the other views</summary>

### Monthly | Price and valuation
![Price and valuation](images/02-price-valuation.jpg)

### Quarterly | Profitability and EPS
![Profitability and EPS](images/03-profitability-eps.jpg)

### Quarterly | Balance sheet and financial structure
![Balance sheet and financial structure](images/04-balance-sheet.jpg)

### Quarterly | Cash flow and operating efficiency
![Cash flow and operating efficiency](images/05-cash-flow.jpg)

### Quarterly | Income statement detail
![Income statement detail](images/06-income-statement-detail.jpg)

### Quarterly | Balance sheet detail
![Balance sheet detail](images/07-balance-sheet-detail.jpg)

### Quarterly | Cash flow statement detail
![Cash flow statement detail](images/08-cash-flow-detail.jpg)

### Annual | Annual overview
![Annual overview](images/09-annual-overview.jpg)

</details>

## Technical highlights

- **Data extraction and cleaning (Power Query):** Connects to 7 FinMind datasets and converts year-to-date cash flow figures into single-quarter figures.
- **Data model:** A calendar table links monthly revenue, share price and quarterly financials. Quarterly data joins on a separate quarter-date column, so selecting any month returns the quarter it belongs to.
- **Metrics (DAX and Power Query):** Include trailing-four-quarter EPS, annualized ROE and ROA, free cash flow and turnover days. Annual metrics ignore the year and month filter.
- **Dividend attribution:** TSMC moved to quarterly dividends, so the payout ratio is calculated by the year and quarter in which the earnings were made, not the year the dividend was paid.
- **Single-page navigation:** Bookmarks control which charts are shown, and the year and month filter is kept when switching views.
- **Version control:** Saved in the PBIP project format, so the report and data model are readable text files.

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) on a Windows computer.
2. At the top of this page, choose **Code → Download ZIP**, then extract the whole folder.
3. Open `2330台積電財務分析.pbip`.
4. Click **Refresh now** at the top of the window twice: the first refresh updates the relationships and the second loads the data. If asked how to authenticate, choose **Anonymous**.
5. In Power BI Desktop, hold **Ctrl** and click a button in the left-hand menu to switch views.

FinMind allows up to 300 requests an hour without registration. If loading fails, try again later.

## Metric notes

- Amounts are in millions of New Taiwan dollars (NT$). Per-share figures are in NT$.
- Free cash flow = operating cash flow + investing cash flow.
- Annual figures for the most recent year are cumulative for the periods published so far, not the full year.
- The latest closing price, P/E, P/B and dividend yield each use their own most recent data, so they may be one trading day apart.

## Data source and disclaimer

Data source: [FinMind](https://finmindtrade.com/), based on public information from the Taiwan Stock Exchange (TWSE) and other sources.

This project was developed with AI assistance.

This is a non-commercial project for learning and portfolio purposes only. It is not affiliated with TSMC or FinMind, and nothing here is investment advice. The project files contain no data. Users retrieve the data from FinMind themselves after opening the report and should follow its [terms of use](https://finmind.github.io/en/Disclaimer/).
