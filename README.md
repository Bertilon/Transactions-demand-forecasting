# Transactions-demand-forecasting
# Daily Transaction Demand: Seasonality, Calendar Effects & Baseline Forecasting

Exploratory analysis and baseline demand forecasting on **4.5 years of daily transaction volume** across 54 retail locations (2013–2017). The project quantifies weekly seasonality, payday cycles, and holiday effects, and demonstrates how structured error diagnostics uncover structural limitations of lag-based forecasting models.

---

## Business Objective

Accurate daily volume forecasting is critical for operational planning—such as cash replenishment, staffing, and inventory allocation—where both under-forecasting (stockouts / cash-outs) and over-forecasting (idle capital) carry direct operational costs.

This analysis answers four practical questions:
1. What are the core **data quality traps** hidden in raw daily transaction logs and holiday calendars?
2. How strong are **weekly** and **within-month (payday)** demand cycles once seasonal distortions are separated?
3. What is the measurable impact of **December peaks** and **national holidays/events** compared to regular days?
4. How much error does a **weekly seasonal baseline ($t-7$)** remove, and what specific calendar mechanisms drive its largest misses?

---

## Dataset & Data Quality Audit

Source: Kaggle *Store Sales - Time Series Forecasting* (`transactions.csv`, `stores.csv`, `holidays_events.csv`).

* **Scope:** `83,488` store-day observations across `54` locations (`2013-01-01` to `2017-08-15`, `1,688` calendar days).
* **Distribution:** Right-skewed daily store volume (`min = 5`, `median = 1,393`, `mean = 1,694.6`, `max = 8,359`), reflecting strong peak-day spikes.
* **Hidden missing dates:** Although `transactions.csv` contains zero explicit `NaN` values, reindexing the aggregated series to a continuous daily calendar (`.asfreq('D')`) revealed **6 network-wide closed days** (primarily Dec 25) and partial closures on New Year's Day (only 1 store open). Treating missing dates explicitly prevents silent lag misalignment.
* **Safe calendar join (`LEFT JOIN`):** Raw `holidays_events.csv` contains multiple overlapping entries per date, local/regional holidays, and legally shifted dates (`transferred = True`). Filtering to active national events (`locale == 'National'`, `transferred == False`, excluding make-up `Work Day` entries) and deduplicating by date preserved the exact row count (`83,488`) after `pd.merge()`.

---

## Key Analytical Findings

### 1. Weekly Seasonality & Within-Month Payday Wave
* Transaction volume exhibits a strong weekly cycle peaking over the weekend.
* Raw monthly averages initially placed days **23, 24, and 31** among the top 10 busiest days of the month—an artifact of extreme pre-Christmas and New Year's Eve spikes distorting the annual mean.
* **Isolating January–November** removes the December distortion and reveals a clean, monotonic post-payday decay across the first five days of the month:

| Day of Month (Jan–Nov) | Avg. Daily Transactions / Store |
| :---: | :---: |
| **1** | 1,826.4 |
| **2** | 1,786.8 |
| **3** | 1,749.5 |
| **4** | 1,737.7 |
| **5** | 1,731.3 |

### 2. Quantified Calendar Effects (Regular Days vs. December & Holidays)

| Day Category | Observations | Mean Transactions | Median Transactions | Mean Uplift vs. Regular |
| :--- | :---: | :---: | :---: | :---: |
| **Regular day (Jan–Nov)** | 72,314 | 1,662.4 | 1,377.0 | Baseline |
| **December (non-holiday)** | 4,774 | 1,896.8 | 1,504.0 | **+14.1%** |
| **National holiday / event** | 6,400 | 1,907.1 | 1,514.5 | **+14.7%** |

*Note: Under `locale == 'National'`, the holiday table groups public holidays (`Holiday`) alongside pre-holiday peaks (`Additional`, e.g., Dec 24/31) and commercial surges (`Event`, e.g., Mother's Day, Black Friday), which explains the positive net volume uplift on open days.*

![Seasonality Profiles](images/seasonality_profiles.png)

---

## Baseline Forecasting & Error Diagnostics

Models were evaluated on a strict **chronological holdout split** (`2017-01-02` to `2017-08-15`, `226` days) using total daily network transactions.

| Model | Logic | MAE (transactions/day) | MAPE (%) |
| :--- | :--- | :---: | :---: |
| **Naive ($t-1$)** | Previous day's volume | 7,673.9 | 8.43% |
| **Seasonal Naive ($t-7$)** | Same weekday, 7 days prior | **5,685.4** | **6.31%** |

* Accounting for weekly seasonality alone reduced **MAE by 25.9%** (~1,989 fewer mispredicted transactions/day) and lowered **MAPE by 2.12 percentage points**.

![Actual vs Seasonal Baseline](images/forecast_baseline_60d.png)

### Top 5 Largest Forecast Misses ($t-7$ Model, 2017)

| Date | Actual | Forecast ($t-7$) | Absolute Error | Root Cause |
| :--- | :---: | :---: | :---: | :--- |
| `2017-01-08` | 96,784 | 1,642 | **95,142** | **Holiday echo:** mirrors near-closed New Year's Day (`2017-01-01`) |
| `2017-01-06` | 89,963 | 127,771 | **37,808** | **Holiday echo:** mirrors pre-NYE surge (`2016-12-30`) |
| `2017-01-07` | 102,954 | 135,568 | **32,614** | **Holiday echo:** mirrors New Year's Eve peak (`2016-12-31`) |
| `2017-01-09` | 82,111 | 107,718 | **25,607** | **Holiday echo:** mirrors post-NY holiday spillover (`2017-01-02`) |
| `2017-05-01` | 106,440 | 81,901 | **24,539** | **Compound calendar effect:** Labor Day overlapping with 1st-of-month payday |

**Operational takeaway:** Four of the five worst daily misses are not caused by unusual demand on the target day itself, but by **holiday echoes** propagated from $t-7$. Any production forecasting model should therefore include both current-day holiday flags and **lagged holiday indicators** (e.g., `was_holiday_7d_ago`) or fall back to a multi-week weekday median after major holidays.

---

## Next Steps

1. **Feature-based regression (Ridge / LightGBM):** incorporate weekday, payday-window flags (days 1–5 and 15), holiday categories (`Holiday` vs. `Additional` vs. `Event`), and a `holiday_lag_7` indicator to eliminate holiday echoes and beat the `6.31%` MAPE baseline.
2. **Location-level modeling:** segment forecasts by store `type` and `cluster` from `stores.csv` to capture local holiday effects (`locale == 'Local'` / `'Regional'`).

---

## Repository Structure & Tech Stack

* **Tools:** Python 3, `pandas`, `NumPy`, `Matplotlib`, `scikit-learn`, Google Colab
* **Files:**
  * `transaction_demand_forecasting.ipynb` — full reproducible analysis notebook
  * `images/` — exported seasonality and forecast comparison charts
