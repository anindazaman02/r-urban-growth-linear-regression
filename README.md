# Linear Regression and OLS Trend Analysis of Urban Expansion

[![Language](https://img.shields.io/badge/Language-R%20%2F%20RStudio-blue?logo=r&logoColor=white)](https://www.r-project.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Project Overview
This repository contains a standalone statistical processing script written in R to model long-term urban land surface expansion profiles using Ordinary Least Squares (OLS) linear regression. The script ingests historical surface area measurements (derived from multi-temporal satellite classification datasets spanning 1990 to 2024), calculates the linear growth trajectory, and outputs high-resolution validation plots alongside standardized tabular summaries.

---

## 📊 Statistical Methodology & Workflow

The code executes a precise four-stage data-modeling pipeline:

### 1. Data Ingestion
* Uses the `readxl` library to stream tabular metrics out of an active Microsoft Excel workbook (`Output.xlsx`).
* Ingests chronological attributes mapped under independent (`Year`) and dependent (`Total Area` in $\text{km}^2$) parameters.

### 2. OLS Regression Modeling
* Fits a classical simple linear regression model via the `lm()` architecture:
  $$\text{Total Area} = \beta_1(\text{Year}) + \beta_0 + \epsilon$$
* Extracts the exact **Growth Slope ($\beta_1$)** to define the directional expansion rate in $\text{km}^2/\text{year}$.
* Isolates the **$Y\text{-Intercept } (\beta_0)$** and the **Coefficient of Determination ($R^2$)** to measure the total variance explained by the chronological timeline.

### 3. Visual Trend Plotting
* Automatically initiates an isolated graphical device pipeline via `png()` to draw a publication-ready chart panel ($800 \times 600$ pixel layout).
* Compiles a scatter plot of empirical coordinates, superimposed with a bold line of best fit (`abline`) to visually document the trajectory of urban expansion.

### 4. Tabular Data Export
* Consolidates the derived statistical constants into a structured data frame matrix.
* Uses the `writexl` wrapper to write a clean, rounded `.xlsx` workbook summary for seamless inclusion into research papers or appendice tables.

---

## 💻 Repository Structure & Usage

### File Directory
* `urban_growth_regression.R` — Main script file containing the structural R source code.

### Prerequisites & Dependencies
To execute this script locally, ensure you have R or RStudio installed along with the following packages:
```r
install.packages("readxl")
install.packages("writexl")
