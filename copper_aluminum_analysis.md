Econometric Analysis of Copper & Aluminum Prices during COVID-19
================
Simon Gühring
09 Juli 2026

## Overview

R code and output for an econometric analysis of **copper** and
**aluminum** futures during COVID-19, on free Yahoo Finance data. The
full write-up and interpretation are in the accompanying term paper
([`Term_Paper_Simon_Gühring.pdf`](Term_Paper_Simon_Gühring.pdf)) in this
repository.

| Metal    | Yahoo ticker | Contract                               |
|----------|--------------|----------------------------------------|
| Copper   | `HG=F`       | COMEX copper, continuous front-month   |
| Aluminum | `ALI=F`      | COMEX aluminum, continuous front-month |

Analysis window: **2020-01-02 to 2022-12-30**.

``` r
library(quantmod)
library(moments)
library(rugarch)
library(zoo)

set.seed(42)          # deterministic GARCH simulation / rnorm control row

START <- "2020-01-02"
```

## 1. Data

``` r
copper_x <- getSymbols("HG=F",  src = "yahoo", from = START, to = "2022-12-31", auto.assign = FALSE)
alum_x   <- getSymbols("ALI=F", src = "yahoo", from = START, to = "2022-12-31", auto.assign = FALSE)

copper_p <- na.omit(Cl(copper_x))
alum_p   <- na.omit(Cl(alum_x))

# align on common trading days
common   <- as.Date(intersect(index(copper_p), index(alum_p)))
copper_p <- copper_p[common]; alum_p <- alum_p[common]
colnames(copper_p) <- "Copper"; colnames(alum_p) <- "Aluminum"

# export clean source data
write.csv(data.frame(Date = index(copper_p), Copper = as.numeric(copper_p)),
          "copper_HGF_yahoo.csv", row.names = FALSE)
write.csv(data.frame(Date = index(alum_p), Aluminum = as.numeric(alum_p)),
          "aluminum_ALIF_yahoo.csv", row.names = FALSE)

c(copper_obs = nrow(copper_p), aluminum_obs = nrow(alum_p))
```

    ##   copper_obs aluminum_obs 
    ##          756          756

``` r
range(index(copper_p))
```

    ## [1] "2020-01-02" "2022-12-30"

``` r
# log returns (daily and monthly)
copper_ret <- na.omit(diff(log(copper_p)))
alum_ret   <- na.omit(diff(log(alum_p)))

copper_m    <- to.monthly(copper_p, indexAt = "lastof", OHLC = FALSE)
alum_m      <- to.monthly(alum_p,   indexAt = "lastof", OHLC = FALSE)
copper_mret <- na.omit(diff(log(copper_m)))
alum_mret   <- na.omit(diff(log(alum_m)))
```

## 2. Price history & volatility clustering (Fig. 1–2)

``` r
cn <- as.numeric(copper_p) / as.numeric(copper_p)[1]
an <- as.numeric(alum_p)   / as.numeric(alum_p)[1]
plot(index(copper_p), cn, type = "l", col = "blue",
     main = "Normalized Copper and Aluminum Prices",
     xlab = "Date", ylab = "Normalized Price", ylim = range(c(cn, an)))
lines(index(alum_p), an, col = "red")
legend("topleft", c("Copper", "Aluminum"), col = c("blue", "red"), lwd = 2, bty = "n")
```

![](figures/fig1-normalized-prices-1.png)<!-- -->

``` r
Aluminum     <- alum_p
Aluminum_ret <- periodReturn(Aluminum, period = 'daily', type = 'log', leading = TRUE)
chart_Series(Aluminum)
add_TA(Aluminum_ret)
```

![](figures/fig2-volatility-aluminum-1.png)<!-- -->

``` r
Copper     <- copper_p
Copper_ret <- periodReturn(Copper, period = 'daily', type = 'log', leading = TRUE)
chart_Series(Copper)
add_TA(Copper_ret)
```

![](figures/fig2-volatility-copper-1.png)<!-- -->

## 3. Autocorrelation (Fig. 3–5)

``` r
par(mfrow = c(1, 2))
acf(as.numeric(copper_p), main = "Series Copper")
acf(as.numeric(alum_p),   main = "Series Aluminum")
```

![](figures/fig3-acf-prices-1.png)<!-- -->

``` r
par(mfrow = c(1, 2))
acf(as.numeric(copper_ret), lag.max = 250, main = "Copper returns")
acf(as.numeric(alum_ret),   lag.max = 250, main = "Aluminum returns")
```

![](figures/fig4-acf-returns-1.png)<!-- -->

``` r
par(mfrow = c(1, 2))
acf(abs(as.numeric(copper_ret)), lag.max = 250, main = "Copper |returns|")
acf(abs(as.numeric(alum_ret)),   lag.max = 250, main = "Aluminum |returns|")
```

![](figures/fig5-acf-absreturns-1.png)<!-- -->

## 4. Non-normality (Fig. 6–7)

``` r
dens_plot <- function(r, ttl) {
  r <- as.numeric(r)
  plot(density(r), col = "black", main = ttl, xlab = "")
  curve(dnorm(x, mean(r), sd(r)), col = "red", add = TRUE)
}
par(mfrow = c(2, 2))
dens_plot(copper_ret,  "Density Estimator Copper daily")
dens_plot(copper_mret, "Density Estimator Copper monthly")
dens_plot(alum_ret,    "Density Estimator Aluminum daily")
dens_plot(alum_mret,   "Density Estimator Aluminum monthly")
```

![](figures/fig6-density-1.png)<!-- -->

``` r
# Shapiro-Wilk, excess kurtosis, skewness (a normal sample as control)
norm_row <- function(r) {
  r  <- as.numeric(r)
  sw <- shapiro.test(r)
  c(Shapiro = unname(sw$statistic), p = sw$p.value,
    ExcessKurtosis = moments::kurtosis(r) - 3, Skewness = moments::skewness(r))
}
daily_tbl <- rbind(
  Copper_ret_daily   = norm_row(copper_ret),
  Aluminum_ret_daily = norm_row(alum_ret),
  Normal_distr       = norm_row(rnorm(length(copper_ret))))
monthly_tbl <- rbind(
  Copper_ret_monthly   = norm_row(copper_mret),
  Aluminum_ret_monthly = norm_row(alum_mret),
  Normal_distr         = norm_row(rnorm(length(copper_mret))))

round(daily_tbl, 6)
```

    ##                     Shapiro        p ExcessKurtosis  Skewness
    ## Copper_ret_daily   0.985676 0.000001       1.517586 -0.105832
    ## Aluminum_ret_daily 0.982454 0.000000       1.750108 -0.219524
    ## Normal_distr       0.999068 0.972987      -0.024604  0.000676

``` r
round(monthly_tbl, 6)
```

    ##                       Shapiro        p ExcessKurtosis  Skewness
    ## Copper_ret_monthly   0.978498 0.709691      -0.049663 -0.302616
    ## Aluminum_ret_monthly 0.949655 0.110584      -0.396892 -0.556980
    ## Normal_distr         0.971947 0.498937      -0.261460  0.385969

## 5. Sample-volatility VaR backtest (Fig. 8–9)

``` r
rw_size <- 120
ALPHA   <- 0.05
z       <- qnorm(ALPHA)                       # -1.645, the 5% normal VaR quantile

Sample_Volatility <- Copper_ret*0
VaR_Forecast      <- Copper_ret*0
for (i in rw_size:(length(Copper_ret)-1)){
  Sample_Returns       <- Copper_ret[(i-rw_size+1):i]
  Sample_Volatility[i] <- sd(Sample_Returns)*sqrt(250)          # annualized, for display
  VaR_Forecast[i+1]    <- mean(Sample_Returns) + z*sd(Sample_Returns)
}

chart_Series(Copper_ret, name = "Forecast with Sample Volatility - Copper Returns")
add_TA(VaR_Forecast, on = 1, col = "black")
add_TA(Sample_Volatility, col = "black")
```

![](figures/fig8-samplevol-var-1.png)<!-- -->

``` r
# violation = actual return below the VaR forecast. During the first rw_size days
# the forecast is still 0, so every down-day counts (the warm-up "wall" over
# Jan-Jul 2020); the reported rate excludes that warm-up.
viol_sv_plot <- as.numeric(VaR_Forecast) > as.numeric(Copper_ret)
viol_sv <- viol_sv_plot; viol_sv[1:rw_size] <- FALSE
rate_sv <- sum(viol_sv) / (length(Copper_ret) - rw_size)

plot(index(Copper_ret), as.numeric(viol_sv_plot), type = "h",
     main = "Interval of Violations", xlab = "", ylab = "")
```

![](figures/fig9-violations-samplevol-1.png)<!-- -->

## 6. GARCH(1,1) VaR backtest (Fig. 10–11)

``` r
# rolling GARCH(1,1): refit each day on the trailing window
VaR_GARCH_Forecast <- Copper_ret*0
for (i in rw_size:(length(Copper_ret)-1)){
  Sample_Returns <- Copper_ret[(i-rw_size+1):i]
  garch.setup <- ugarchspec(mean.model     = list(armaOrder = c(0, 0), include.mean = TRUE),
                            variance.model = list(model = "sGARCH", garchOrder = c(1, 1)),
                            distribution.model = "norm")
  ok <- TRUE
  tryCatch({fit <- ugarchfit(garch.setup, data = Sample_Returns, solver = "hybrid")},
           error = function(e) ok <<- FALSE, warning = function(w) w)
  if (ok){
    sim_returns             <- fitted(ugarchsim(fit, n.sim = 1, n.start = 0, m.sim = 1000, startMethod = "sample"))
    VaR_GARCH_Forecast[i+1] <- mean(sim_returns) + z*sd(sim_returns)
  } else VaR_GARCH_Forecast[i+1] <- VaR_GARCH_Forecast[i]
}

chart_Series(Copper_ret, name = "VaR GARCH(1,1) Forecast - Copper Returns")
add_TA(VaR_GARCH_Forecast, on = 1, col = "black")
```

![](figures/fig10-garch-var-1.png)<!-- -->

``` r
viol_g_plot <- as.numeric(VaR_GARCH_Forecast) > as.numeric(Copper_ret)
viol_g <- viol_g_plot; viol_g[1:rw_size] <- FALSE
rate_g <- sum(viol_g) / (length(Copper_ret) - rw_size)

plot(index(Copper_ret), as.numeric(viol_g_plot), type = "h",
     main = "Interval of Violations GARCH", xlab = "", ylab = "")
```

![](figures/fig11-violations-garch-1.png)<!-- -->

## 7. VaR violation rates

``` r
cat(sprintf("Sample-vol VaR violation rate: %.4f\n", rate_sv))
```

    ## Sample-vol VaR violation rate: 0.0519

``` r
cat(sprintf("GARCH(1,1)  VaR violation rate: %.4f (target %.2f)\n", rate_g, ALPHA))
```

    ## GARCH(1,1)  VaR violation rate: 0.0613 (target 0.05)
