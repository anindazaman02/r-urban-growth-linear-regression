# Modeling Urban Expansion in Dhaka (1990–2025): Linear vs. Exponential Growth

This repository contains an R pipeline developed to evaluate and compare long-term urban growth trajectories in Dhaka using satellite-derived landcover data from 1990 to 2025. The code fits both an Ordinary Least Squares (OLS) Linear Regression model and a Log-Transformed Exponential Growth model to determine which mathematical curve best characterizes the city's physical expansion over the last three decades.

---

## What the Script Does

1. **Loads and standardizes multi-temporal data:** Ingests the historical urban area data from Excel, handles column name formatting, and cleans missing observations.
2. **Fits two competing growth models:**
   * **OLS Linear Regression:** Tests the hypothesis of steady, constant annual surface growth ($\text{Area} \sim \text{Year}$).
   * **Exponential Regression:** Fits a log-linear model ($\ln(\text{Area}) \sim \text{Year}$) to evaluate compounding urban expansion rates.
3. **Extracts core statistical metrics:** Extracts slope coefficients, standard errors, $R^2$, Adjusted $R^2$, and $p$-values for both models using `broom` and `dplyr`.
4. **Generates a comparative plot:** Creates a clean, dual-model visualization showing the empirical data points alongside the linear (dashed) and exponential (solid) fitted curves.
5. **Exports the summary table:** Formats and exports all regression metrics into an Excel workbook for inclusion in research reports or manuscripts.

---

## Required R Packages

Make sure you have these packages installed before running the script:

```r
install.packages(c("readxl", "writexl", "ggplot2", "broom", "dplyr"))
