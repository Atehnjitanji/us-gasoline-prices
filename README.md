# What explains changes in U.S. gasoline prices?

**When Brent crude rose by $10 a barrel, how much more did drivers pay at the pump?** In my three-variable model, a rise of that size was associated with **21.3 cents more per gallon** of regular gasoline in the same month, holding changes in population growth and the federal funds rate constant.

I analyzed 289 monthly observations from January 2000 through January 2024. Gasoline and crude prices moved in the same direction about three months out of four. The size of the move varied considerably.

![Scatterplot of monthly changes in Brent crude and U.S. gasoline prices. They moved in the same direction in 215 of 288 months.](gasoline-and-brent.svg)

In March 2022, Brent rose $18.17 per barrel and gasoline rose 70.45 cents per gallon. In November 2008, Brent fell $19.25 per barrel and gasoline fell about 90 cents per gallon. The chart shows the observed changes. The 21.3-cent estimate comes from the regression below.

## Did all seven predictors help?

| Ordinary least squares model | Monthly changes | R² | Adjusted R² |
| --- | ---: | ---: | ---: |
| Seven predictors | 288 | 61.33% | 60.37% |
| Three predictors | 288 | 61.12% | 60.71% |

The smaller model kept changes in Brent crude prices, the population growth rate and the effective federal funds rate. Adding vehicle sales, transit ridership, real disposable income and the dollar–euro exchange rate raised R² by just **0.21 percentage points**. Adjusted R², which accounts for the number of predictors, favored the smaller model.

## How I built the models

1. I plotted eight monthly series from Federal Reserve Economic Data (FRED) and used Augmented Dickey–Fuller tests to check for unit roots.
2. I took first differences of six series and tested them again. The income and interest-rate series were already expressed as monthly percentage changes and passed the initial tests.
3. I aligned the resulting 288 months, estimated both models in R and examined residual plots for the smaller model.

The models describe historical, same-month relationships. They cannot establish causation. Because I used the full sample to fit and compare the models, the R² values measure in-sample fit. A forecasting study would need predictors available before each forecast and a later evaluation period.

## Reproduce the results

[Read the R Markdown analysis](gasoline-prices.Rmd) · [View the monthly data](monthly-data.csv) · [Check sources and units](data-dictionary.md)

Download the files into one folder. In RStudio, open that folder as the working directory. Run the first line once to install the packages, then run the second line to build the HTML report. Rendering requires Pandoc, which is available with RStudio.

```r
install.packages(c("rmarkdown", "knitr", "dplyr", "tseries"))
rmarkdown::render("gasoline-prices.Rmd")
```

The report checks the date sequence, sample sizes and model fit against the original results. It includes a scatterplot of the monthly changes, regression summaries and diagnostic plots.

**Ateh Nji-Tanji** · Bridgewater College · May 2024

This portfolio edition retains the original data and model specifications. It adds documentation, checks and a comparison of the directions of monthly price changes.
