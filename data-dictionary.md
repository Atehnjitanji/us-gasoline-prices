# Monthly data and sources

The [project CSV](monthly-data.csv) preserves the values and column names used for the May 2024 analysis. It covers January 2000 through January 2024. Dates use day/month/year, so `01/02/2000` means February 1, 2000. Each row represents a month.

The links point to the underlying series at the Federal Reserve Bank of St. Louis. A new download may differ because of revisions, frequency choices or rounding. Use the included CSV to reproduce the results.

| Column | Source | Unit in the CSV | Regression input |
| --- | --- | --- | --- |
| `Gas_price` | [GASREGW](https://fred.stlouisfed.org/series/GASREGW) | Monthly average U.S. regular gasoline price in dollars per gallon | Monthly difference, the outcome |
| `Crude_prices` | [POILBREUSDM](https://fred.stlouisfed.org/series/POILBREUSDM) | Brent crude in dollars per barrel | Monthly difference |
| `Pgrowth_rate` | [POPTHM](https://fred.stlouisfed.org/series/POPTHM) | Monthly population growth in percent | Change in the growth rate in percentage points |
| `fff_rate` | [FEDFUNDS](https://fred.stlouisfed.org/series/FEDFUNDS) | Monthly percent change in the effective federal funds rate, rounded to one decimal | As recorded |
| `Income_rate` | [DSPIC96](https://fred.stlouisfed.org/series/DSPIC96) | Monthly percent change in real disposable personal income | As recorded, full model only |
| `Veh_sold` | [TOTALSA](https://fred.stlouisfed.org/series/TOTALSA) | Vehicle sales in millions of units at a seasonally adjusted annual rate | Monthly difference, full model only |
| `Ridership` | [TRANSITD11](https://fred.stlouisfed.org/series/TRANSITD11) | Thousands of unlinked public transit trips, seasonally adjusted | Monthly difference, full model only |
| `us_euro` | [DEXUSEU](https://fred.stlouisfed.org/series/DEXUSEU) | Monthly average U.S. dollars per euro | Monthly difference, full model only |
| `Season` | Calendar label | Winter, Spring, Summer or Fall | Excluded from both models |

## Reading the results

- A first difference is the current value minus the previous month's value. The January 2000 row provides the starting point, so both regressions cover February 2000 through January 2024.
- For the effective federal funds rate, a move from 2% to 3% represents a 50% relative increase. The `fff_rate` field would record 50, even though the difference is just one percentage point. Relative changes can be large when the rate starts near zero.
- The project workbook contains the December 2023 and January 2024 ridership values in a supplemental date/value pair. The CSV includes both observations. Ridership enters only the full model.
- The smaller model estimates a coefficient of 0.0212847 for the change in Brent crude. Multiplying by 10 dollars per barrel and 100 cents per dollar gives 21.28 cents per gallon, with the other predictors fixed.
