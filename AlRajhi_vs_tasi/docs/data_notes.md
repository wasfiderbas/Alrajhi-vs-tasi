# Data Notes: Al Rajhi Bank vs TASI

Audit trail for the project. Items in [8/12/2026] are facts only the author knows: fill them in before publishing.

## 1. Sources and run record

| Item | Detail |
|---|---|
| Al Rajhi prices | Kaggle `hassanjameelahmed/al-rajhi-stock-data-analysis-20102025`, file `AL_Rjehei.csv`, 3,925 rows, 6 columns, downloaded [5/12/2026] |
| Al Rajhi Close, Adj Close, dividends | Yahoo Finance `1120.SR` via yfinance, downloaded [5/12/2026] |
| TASI | Investing.com "Tadawul All Share Historical Data" CSV, 3,971 rows, 2010-03-03 to 2025-12-31, downloaded 
[5/12/2026] |
| Notebook | `notebook/AlRajhi_analysis.ipynb`, last full run on [8/12/2026] |
| Power BI file | `dashboard/AlRajhi_vs_TASI.pbix`, last saved [8/12/2026] |

Yahoo adjusts old prices when new bonus issues or dividends occur, so a re-run after the dates above can give slightly different price levels.

## 2. Cleaning log

| Step | Result |
|---|---|
| Rows before cleaning | 3,925 |
| Zero-volume days removed | 172 |
| Rows after cleaning | 3,753 |
| Common dates with TASI and Yahoo | 3,690 |
| Duplicate dates, missing values, non-positive prices, High < Low | none |
| Max / min daily return after cleaning | +10.84% / -8.11% (Kaggle series) |
| Largest gaps between trading days | up to 11 days, consistent with Eid holidays |

**Issue found:** the raw file had false price spikes on zero-volume days (+146.2% followed by about -59% on the next day, 2010–2013, and +166.7% on 2013-06-27). The Saudi market has a 10% daily limit, so these are not real trades.

**Likely cause (inference, not confirmed with the data provider):** the zero-volume rows hold old, unadjusted prices. The jump sizes match the cumulative bonus-issue factors: 1.5385 × 1.60 = 2.462 (2019 and 2022 issues) and 1.0833 × 1.5385 × 1.60 = 2.667 (2014, 2019 and 2022).

**Action:** all zero-volume rows removed; returns recomputed on the remaining days.

## 3. Validation

- **Constant adjustment:** the Kaggle file equals Yahoo Adj Close × 1.555 at all 16 year-ends, so it is a dividend- and split-adjusted series. Of the 1.555, 1.500 is the 2026 bonus issue (1 for 2), which Yahoo has already applied; the remainder is the post-2025 dividend adjustment (my arithmetic).
- **2021 return** (+97.2% dividend-adjusted, +92.7% price-only) is consistent with Argaam and Bloomberg reports (stock about +90% over 52 weeks, company profit +39%, TASI +30%).
- **Trough on 2023-10-23** matches Argaam: close SAR 63.50, lowest since May 2021. The April 2022 peak (SAR 179.4 before the 60% bonus issue) adjusts to about 112, which is consistent with the -42.8% drawdown.
- **TASI year-end levels:** 2021 (11,282) and 2023 (11,967) match published values; 2024 (12,036) is within 0.3% of a secondary source.

## 4. Dividends

- The Kaggle series is dividend-adjusted, so its CAGR (11.7%) is a **total-return** figure. Price-only CAGR (Yahoo Close) is 8.1%.
- Yahoo has **no dividend records for 2022**; 2020 shows one payment (unverified); 2010 shows one because the data starts in March.
- Effect of the 2022 gap: estimated at about 0.1 percentage points of CAGR and about 1.4 points of 2022 return, so conclusions do not change.
- Optional correction in the notebook (`EXTRA_DIVIDENDS`): [CHOOSE ONE]
  - **Not used.** Reported total-return CAGR stays at 11.7%, described as "slightly understated".
  - **Used real Argaam values:** [list the two 2022 ex-dates and "Dividends*" amounts]; resulting CAGR [VALUE]%.
  - **Used example values only:** the 11.79% figure is a sensitivity check and must not be reported as exact.

## 5. Results (from the notebook run)

| | CAGR | Volatility | Sharpe | Max drawdown |
|---|---|---|---|---|
| Al Rajhi, price only | 8.1% | 22.4% | 0.49 | -44.7% |
| Al Rajhi, with dividends | 11.7% | 22.4% | 0.64 | -42.8% |
| TASI, price index | 3.1% | 16.9% | 0.28 | -51.4% |

Beta vs TASI 1.01; correlation 0.76; Al Rajhi (price) beat TASI in 11 of 16 calendar years. If a new run gives different numbers, update this table and the README.

## 6. Extreme moves kept (|return| > 7%, high volume)

| Date | Move | Status |
|---|---|---|
| 2011-03-02 / 03-06 | -8.0% / +8.4% | real, cause not verified |
| 2014-12-16 / 12-18 | -7.1% / +10.3% | **+10.3% is slightly above the 10% limit and is unexplained** (previous row is the day before, so not a gap effect) |
| 2015-08-25 | +7.7% | cause not verified |
| 2017-06-21 | +10.0% | at the limit |
| 2020-03-08 / 09 / 10 | -7.0% / -8.1% / +8.8% | March 2020 market crash, individual days not verified |
| 2020-05-03 | -8.0% | cause not verified |
| 2025-09-24 | +9.9% price, +10.8% adjusted | probably an ex-dividend effect, not verified |

## 7. Open items

- Causes of the falls in 2014 (Al Rajhi -23.9% against TASI -2.4%), June 2022 (-16.6% for the month) and February 2023 (-14.3%). No cause is claimed anywhere until verified.
- 2020 dividend count.
- Power BI: line charts must use the plain `Date` field (not the date hierarchy) and a log scale on the growth chart; the year slicer must cover 2010–2025; confirm the relationship `annual_pbi[Year]` to `daily_powerbi[Year]`.

## 8. Assumptions and limitations

- Risk-free rate = 0% in Sharpe ratios, which overstates Sharpe when Saudi rates were high.
- 250 trading days per year for annualizing.
- 2010 return covers March to December only.
- Drawdown is measured from the highest price since March 2010 (it does not reset each year).
- TASI is a price index (no dividends); the fair comparison is Al Rajhi price-only against TASI.
- The 2026 bonus issue (1 for 2) is not reflected in the Kaggle file; later downloads will be re-based.
- No transaction costs or taxes. This is analysis for learning, not investment advice.
