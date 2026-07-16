# Copper & Aluminum Futures during COVID-19

An econometric study of **copper** and **aluminum** futures over the COVID-19 period
(2020–2022), built entirely on free, openly available Yahoo Finance data.
Each analysis below is framed as **Task → Analysis → Finding**.

- **Paper** (full write-up & interpretation): [`Term_Paper_Simon_Gühring.pdf`](Term_Paper_Simon_Gühring.pdf)
- **Code + output:** [`copper_aluminum_analysis.md`](copper_aluminum_analysis.md) &nbsp;·&nbsp; source: [`copper_aluminum_analysis.Rmd`](copper_aluminum_analysis.Rmd)

## Data

| Metal | Yahoo ticker | Contract |
|-------|--------------|----------|
| Copper   | `HG=F`  | COMEX copper, continuous front-month |
| Aluminum | `ALI=F` | COMEX aluminum, continuous front-month |

Window: **2020-01-02 to 2022-12-30** (756 trading days per metal). Prices are pulled
live via `quantmod::getSymbols`; a clean copy is saved in
[`copper_HGF_yahoo.csv`](copper_HGF_yahoo.csv) and
[`aluminum_ALIF_yahoo.csv`](aluminum_ALIF_yahoo.csv).

## At a glance

| # | Task | Analysis | Finding |
|---|------|----------|---------|
| 1 | How did the two metals behave through the COVID shock? | Normalized price paths; price charts with a returns sub-panel | Both collapse to ~0.8 in Q1 2020, recover together, and spike in early 2022 — volatility arrives in clusters |
| 2 | Are returns predictable from their own past? | ACF of prices, returns and \|returns\| | Prices are near-unit-root; **returns show no usable autocorrelation**, but \|returns\| decay slowly → volatility clustering |
| 3 | Are returns normally distributed? | Shapiro–Wilk, excess kurtosis, skewness — daily vs. monthly | **Daily: fat-tailed and clearly non-normal. Monthly: normality cannot be rejected** |
| 4 | Can a simple rolling volatility forecast risk? | 1-step-ahead 5% VaR, 120-day rolling sample volatility, backtest | Violation rate **5.19 %** vs. 5 % target — well calibrated |
| 5 | Does GARCH(1,1) forecast risk better? | Rolling GARCH(1,1), refit daily, same backtest | Violation rate **6.13 %** — reacts faster to spikes, but slightly over-rejects |

---

## 1–2 · Price behaviour and volatility clustering

**Task.** Characterise how copper and aluminum moved through the pandemic, and test
whether that movement is predictable.

**Analysis.** Normalized price paths, plus autocorrelation functions of prices,
returns and absolute returns.

**Finding.** Prices are strongly autocorrelated (random-walk behaviour), while
returns are essentially uncorrelated — there is no linear edge in the returns
themselves. Absolute returns, however, decay slowly: **volatility is predictable
even when direction is not.** That is what motivates the GARCH model below.

![Normalized copper and aluminum prices](figures/fig1-normalized-prices-1.png)

## 3 · Are returns normal?

**Task.** Test the normality assumption that most risk models rely on.

**Analysis.** Shapiro–Wilk, excess kurtosis and skewness, at daily and monthly
frequency, against a simulated normal control.

**Finding.**

| Series | Shapiro–Wilk | p-value | Excess kurtosis | Skewness |
|---|---|---|---|---|
| Copper, daily | 0.9857 | 1e-06 | **+1.52** | −0.11 |
| Aluminum, daily | 0.9825 | <1e-06 | **+1.75** | −0.22 |
| Copper, monthly | 0.9785 | 0.71 | −0.05 | −0.30 |
| Aluminum, monthly | 0.9497 | 0.11 | −0.40 | −0.56 |

Daily returns reject normality decisively and carry clear excess kurtosis (fat
tails). Aggregated to monthly, the excess kurtosis disappears and normality can no
longer be rejected — **aggregational Gaussianity**. Practical consequence: a
Gaussian VaR understates daily tail risk, but is defensible at lower frequency.

## 4–5 · Value-at-Risk backtest

**Task.** Compare two volatility forecasts on the job they actually have to do —
predicting tomorrow's downside.

**Analysis.** 1-step-ahead **5 % VaR** on copper returns, 120-day rolling window,
using (a) rolling sample volatility and (b) a rolling **GARCH(1,1)** refit each day.
Both are backtested by counting violations (realised return below the forecast VaR).

**Finding.**

| Estimator | Violation rate | Target |
|---|---|---|
| Rolling sample volatility | **5.19 %** | 5 % |
| Rolling GARCH(1,1) | **6.13 %** | 5 % |

Both land close to the nominal level. Over this sample the **sample-volatility
estimator is the better calibrated**, while GARCH(1,1) responds faster to
volatility spikes but over-rejects slightly. For neither model are the violations
evenly spaced — a sign that clustering is not fully captured, and the honest limit
of a single-regime model.

![Copper returns with rolling GARCH(1,1) VaR](figures/fig10-garch-var-1.png)

## Running the analysis

Requires R with `quantmod`, `rugarch`, `moments`, `zoo` and `rmarkdown`:

```r
install.packages(c("quantmod", "rugarch", "moments", "zoo", "rmarkdown"))
rmarkdown::render("copper_aluminum_analysis.Rmd")
```
