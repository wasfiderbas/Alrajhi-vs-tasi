# Al Rajhi Bank vs TASI: Stock Performance and Risk Analysis (2010–2025)

**Author:** Wasfi Derbas · **GitHub:** wasfiderbas 

Tools: Python (pandas, yfinance, matplotlib), SQL (SQLite), Power BI. Structure follows the Google Data Analytics process: Ask, Prepare, Process, Analyze, Share, Act.

---

## 1. Ask

> How has Al Rajhi Bank's stock performed from March 2010 to December 2025 in terms of return, risk and drawdowns, and how does it compare with the Saudi market index (TASI)?

## 2. Prepare

| Data | Source | Notes |
|---|---|---|
| Al Rajhi daily prices (3,925 rows) | Kaggle: `hassanjameelahmed/al-rajhi-stock-data-analysis-20102025` | Date, Open, High, Low, Close, Volume |
| Al Rajhi Close, Adj Close, dividends | Yahoo Finance (`1120.SR`) via `yfinance` | Used to separate price-only from dividend-adjusted returns |
| TASI daily index levels (3,971 rows) | Investing.com historical data (CSV download) | Price index, no dividends |

Download date: [5/12,2026]. Raw files are not redistributed here; see the sources above.

## 3. Process (data cleaning)

- **172 zero-volume days removed** (3,925 rows to 3,753). Many carried false price spikes of about +146% followed by about -59% the next day, which is impossible under the 10% daily limit.
- **Cause (inference):** the spike sizes match the cumulative bonus-issue factors. 1.5385 × 1.60 = 2.462 (2019 and 2022 issues) and 1.0833 × 1.5385 × 1.60 = 2.667 (2014, 2019 and 2022). The zero-volume rows appear to hold old, unadjusted prices.
- **Checks passed:** no duplicate dates, no missing values, no non-positive prices; after cleaning, daily returns range from -8.1% to +10.8%. Gaps of up to 11 days coincide with Eid holidays.
- **Cross-validation:** the cleaned file equals Yahoo's adjusted close times a constant 1.555 at all 16 year-ends, and the 2021 return, 2023 trough and TASI year-end levels match published figures.
- **Common dates:** returns are computed only on the 3,690 dates shared by Al Rajhi and TASI.

## 4. Analyze

**Summary, 3 March 2010 to 31 December 2025**

| | CAGR | Volatility | Sharpe* | Max drawdown |
|---|---|---|---|---|
| Al Rajhi (price only) | 8.1% | 22.4% | 0.49 | -44.7% |
| Al Rajhi (with dividends) | 11.7% | 22.4% | 0.64 | -42.8% |
| TASI (price index) | 3.1% | 16.9% | 0.28 | -51.4% |

\*Risk-free rate assumed 0%.

- **Beta vs TASI: 1.01. Correlation: 0.76.**
- Al Rajhi beat TASI in **11 of 16** calendar years (price only; 2010 is a partial year).
- The outperformance is concentrated after 2017. The bank lagged the market in 2011–2014 and in 2022.
- 2021 (+92.7% against +29.8% for TASI) drives much of the gap.
- Drawdowns differ by period: TASI fell further in 2016–2020, Al Rajhi fell further in 2022–2024. Drawdowns are measured from the highest price since 2010.
- The bank's worst drawdown (to 23 October 2023) is consistent with its price falling from the April 2022 peak, adjusted for the 60% bonus issue.

**SQL (SQLite):** best and worst months, years with drawdown worse than -20%, years the bank beat TASI, and days with moves above 5%. Queries are in `notebook/`.

## 5. Share


Power BI dashboard: growth of 100 (log scale), annual returns, drawdown, key metrics and a year slicer.

![Dashboard page 1](AlRajhi_vs_tasi/dashboard/page1.png)
![Dashboard page 2](AlRajhi_vs_tasi/dashboard/pag2.png)
## 6. Act (findings)

1. Over this period an investor in Al Rajhi earned about 8.1% a year from price alone (11.7% with dividends), against 3.1% for the TASI price index.
2. The bank moves with the market (beta about 1) but with higher volatility, and its relative risk changed over time.
3. Results depend heavily on the 2021 rally and on the period chosen.

## Limitations

- Sharpe ratio uses a 0% risk-free rate, which overstates it when Saudi interest rates were high.
- TASI is a price index; the fair comparison is price against price. The dividend-adjusted series is shown separately.
- Yahoo Finance has **no dividend records for 2022**, so total return is slightly understated (estimated at about 0.1 percentage points of CAGR).
- The 2026 bonus issue (1 for 2) is not reflected, because the data ends in December 2025. Re-downloading prices later will change every level.
- No transaction costs or taxes.
- Unverified: the +10.3% move on 2014-12-18 (slightly above the 10% limit), and the causes of the falls in 2014, June 2022 and February 2023. No cause is claimed.

## Repository contents

```
notebook/   Colab notebook (cleaning, analysis, SQL)
data/       daily_powerbi.csv, annual_pbi.csv, metrics.csv
dashboard/  AlRajhi_vs_TASI.pbix, screenshots, PDF export
docs/       data_notes.md
```

---
## How to reproduce

1. Open `notebook/AlRajhi_analysis.ipynb` in Google Colab.
2. Download TASI history from Investing.com ("Tadawul All Share", Historical Data,
   Daily, 03/03/2010 to 12/31/2025) and upload the CSV when the notebook asks.
3. Run all cells. The Al Rajhi data downloads automatically (Kaggle and Yahoo Finance).
