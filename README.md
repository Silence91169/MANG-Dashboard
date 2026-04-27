# MANG Stock Analysis Dashboard

An interactive Tableau dashboard that analyzes stock price and trading volume trends across major tech companies:

- Apple
- Facebook
- Google
- Nvidia
- Tesla
- Twitter

The project combines historical CSV data with Tableau calculations and interactive controls to explore price movement, volume behavior, moving averages, and period-specific summary metrics.

## Live Dashboard

View on Tableau Public: [MANG Analysis Dashboard](https://public.tableau.com/app/profile/shitanshu.singh/viz/MANG_Analysis/Dashboard1?publish=yes)

## Dashboard Preview

![MANG Dashboard Overview](screenshots/overveiw.png)

## Project Structure

```text
MANG-Analysis/
├── README.md
├── dashboard/
│   └── MANG_Analysis.twbx
├── Datasets/
│   ├── Apple.csv
│   ├── Facebook.csv
│   ├── Google.csv
│   ├── Nvidia.csv
│   ├── Tesla.csv
│   └── Twitter.csv
└── screenshots/
    └── overveiw.png
```

## Dataset

The dashboard uses company-level historical stock datasets with the following core fields:

- `Date`
- `Open`
- `High`
- `Low`
- `Close`
- `Adj Close`
- `Volume`
- `MA50`
- `MA200`
- `Previous day close price`
- `Change in price`
- `Percent change in price`
- `Previous day volume`
- `Change in volume`
- `Percent change in volume`

### Coverage by Company

- Apple: 9,909 rows from 1980-12-12 to 2020-04-01
- Facebook: 1,980 rows from 2012-05-18 to 2020-04-01
- Google: 3,932 rows from 2004-08-19 to 2020-04-01
- Nvidia: 5,334 rows from 1999-01-22 to 2020-04-01
- Tesla: 2,457 rows from 2010-06-29 to 2020-04-01
- Twitter: 1,610 rows from 2013-11-07 to 2020-04-01

## Dashboard Features

- Start date and end date sliders for period-based analysis
- Company highlighter and filter controls
- Volume trend visualization
- Price percent change distribution
- 50-day and 200-day moving average comparison
- Detailed price and volume tables by company
- KPI-style summaries for:
  - Last selected day
  - Last day total volume
  - Lowest price in the period
  - Highest price in the period
  - Total volume in the period

## Key Analysis Areas

- Comparing long-term stock behavior across major tech companies
- Identifying periods of strong positive or negative price movement
- Tracking trading volume changes over time
- Using moving averages to understand broader price trends
- Reviewing summary statistics for a selected time window

## Tools Used

- Tableau Public / Tableau Desktop
- CSV files for source data

## How to Open Locally

1. Install Tableau Desktop or Tableau Public Desktop.
2. Open `dashboard/MANG_Analysis.twbx`.
3. If Tableau prompts for data reconnection, point it to the files in `Datasets/`.
4. Use the date sliders and company controls to explore the dashboard.

## Author

Created by Divyanshu Singh.
