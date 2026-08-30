# Melanoma Statistical Analysis in R

A statistical exploration of melanoma patient data using **R and Quarto**, examining relationships between patient age, tumour thickness and survival time through descriptive statistics, visualisation, correlation analysis and linear regression.

## Project Objective

The aim of this project is to explore the characteristics of the melanoma dataset and investigate whether variables such as **tumour thickness and age are associated with patient survival time**.

The analysis combines exploratory data analysis with basic statistical modelling to move from raw observations to interpretable evidence.

## Analysis Performed

- Data structure and quality checks
- Descriptive and summary statistics
- Distribution analysis using histograms
- Categorical analysis using bar charts
- Boxplots for examining spread and potential outliers
- QQ plots for assessing normality
- Correlation analysis between key variables
- Scatter plots with fitted regression lines
- Simple linear regression models

## Key Variables

The analysis focuses primarily on:

- **Survival time**
- **Tumour thickness**
- **Patient age**
- Sex
- Ulceration status
- Patient status at the end of the study

## Key Finding

The exploratory analysis found a **negative association between tumour thickness and survival time** in this dataset. Age appeared approximately normally distributed, while survival time and tumour thickness showed departures from normality.

> This project is an exploratory statistical analysis and should not be interpreted as a clinical or causal conclusion.

## Tools

- **R**
- **Quarto**
- Base R statistical functions
- Data visualisation
- Correlation analysis
- Linear regression

## Repository Contents

```text
statistics-melanoma-analysis/
├── melanoma_analysis.qmd           # Quarto analysis source
├── 2310224_Statistics_Report.html  # Rendered analysis report
├── melanoma (1).csv                # Dataset
└── README.md
```

## Methods

Three simple linear regression relationships were explored:

```r
lm(time ~ thickness, data = melanoma)
lm(time ~ age, data = melanoma)
lm(thickness ~ age, data = melanoma)
```

Correlation analysis was also used to examine relationships among survival time, tumour thickness and age.

## What This Project Demonstrates

This project demonstrates practical experience in:

- exploratory data analysis;
- statistical reasoning;
- interpreting distributions;
- examining relationships between variables;
- regression modelling;
- communicating analysis through a reproducible Quarto report.

## Author

**Patricia Orji**  
AI & Data Analyst | Applied AI | Predictive Analytics | Data Science
