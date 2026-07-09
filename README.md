# Copper & Aluminum Futures during COVID-19

This repository holds the term paper and the R code behind it — an econometric
analysis of **copper** and **aluminum** futures prices over the COVID-19 period
(2020–2022), using free, openly available Yahoo Finance data.

- **Paper** (full write-up & interpretation): [`Term_Paper_Simon_Gühring.pdf`](Term_Paper_Simon_Gühring.pdf)
- **Code + output:** [`copper_aluminum_analysis.md`](copper_aluminum_analysis.md) &nbsp;·&nbsp; source: [`copper_aluminum_analysis.Rmd`](copper_aluminum_analysis.Rmd)

## Data

| Metal | Yahoo ticker | Contract |
|-------|--------------|----------|
| Copper   | `HG=F`  | COMEX copper, continuous front-month |
| Aluminum | `ALI=F` | COMEX aluminum, continuous front-month |

Window: **2020-01-02 to 2022-12-30**. Prices are pulled live via
`quantmod::getSymbols`; a clean copy is saved in
[`copper_HGF_yahoo.csv`](copper_HGF_yahoo.csv) and
[`aluminum_ALIF_yahoo.csv`](aluminum_ALIF_yahoo.csv).

## What's inside

- **Price history & volatility clustering** — normalized prices; price charts with a returns sub-panel.
- **Stylized facts** — autocorrelation of prices, returns and |returns|; non-normality (Shapiro–Wilk, excess kurtosis, skewness), daily vs. monthly.
- **Value-at-Risk** — 1-step-ahead 5% VaR backtests with a rolling sample-volatility estimator and a rolling GARCH(1,1), plus the violation intervals.

![Normalized copper and aluminum prices](figures/fig1-normalized-prices-1.png)

![Copper returns with rolling GARCH(1,1) VaR](figures/fig10-garch-var-1.png)

## Running the analysis

Requires R with `quantmod`, `rugarch`, `moments`, `zoo` and `rmarkdown`:

```r
install.packages(c("quantmod", "rugarch", "moments", "zoo", "rmarkdown"))
rmarkdown::render("copper_aluminum_analysis.Rmd")
```
