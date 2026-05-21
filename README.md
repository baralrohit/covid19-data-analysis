# COVID-19 Data Analysis & Predictive Modeling

A comprehensive R-based data science project analyzing COVID-19 pandemic trends, performing exploratory data analysis, and building predictive models using data from multiple sources.

## Project Overview

This project demonstrates end-to-end data science workflows including data preparation, exploratory analysis, correlation studies, and machine learning modeling. The analysis focuses on understanding COVID-19 spread patterns across countries and continents, identifying trends, and building predictive models.

## Key Components

### Part A: Data Science Foundations
- **Ethical Data Science Principles**: Coverage of data privacy, transparency, and responsible reporting
- **Data Visualization Fundamentals**: Understanding ggplot2 components (data, aesthetic mapping, geometry)
- **Statistical Concepts**: Correlation coefficient properties and interpretation

### Part B: Practical Data Analysis

#### Task 1: Data Preparation & Wrangling
- Load and merge multiple CSV data sources (COVID-19 cases, tests, recoveries, country metadata)
- Data tidying and standardization across dataframes
- Handling missing values and date format consistency
- Feature engineering (Month, Week, Cumulative metrics)

#### Task 2: Exploratory Data Analysis
- Cumulative case tracking by country and continent
- Calculation of derived metrics:
  - Active cases
  - Fatality rates
  - Normalized metrics (per million population)
- Visualization of trends using ggplot2:
  - Time-series line charts of global case progression
  - Top 10 countries by various metrics
  - Faceted visualizations showing multi-metric trends
  - Continent-level statistical boxplots

#### Task 3: Correlation & Predictive Modeling
- Correlation analysis between economic indicators and case numbers
- Train-test data splitting (65-35 ratio)
- Linear regression modeling:
  - **Model 1**: Simple regression (GDP → Cumulative Cases)
  - **Model 2**: Multiple regression (GDP, Tests, Population, GDP per Capita → Cumulative Cases)
- Model evaluation using RMSE metrics
- Comparison of model performance and interpretation

#### Task 4: Dashboard Planning & Strategy
- Data requirements for multi-wave visualization
- Proposed visualization types (bar charts, maps, line charts, pie charts)
- Analysis strategy focusing on virus variants and seasonality
- Data source recommendations (government portals, WHO, ECDC)

## Technologies & Libraries

- **R Base**: Data manipulation and analysis
- **tidyverse**: Data wrangling and transformation
- **ggplot2**: Data visualization
- **caret**: Machine learning utilities
- **GGally**: Correlation visualization
- **caTools**: Data sampling and splitting
- **lubridate**: Date/time handling

## Data Sources

- COVID-19 cases data (daily counts by country)
- COVID-19 testing data (cumulative tests)
- Recovery data (patient recovery statistics)
- Country metadata (population, GDP, GDP per capita, continent)

**Analysis Period**: First wave of COVID-19 pandemic (data snapshot: May 5, 2020)

## Key Insights

1. **Top Affected Countries**: USA, Spain, Italy, Great Britain, Germany, Russia, France, Turkey, Brazil, Iran
2. **Economic Correlation**: Strong relationship between GDP and cumulative COVID-19 cases
3. **Model Performance**: Multiple regression model (Model 2) outperforms simple regression with lower RMSE
4. **Geographic Variation**: Significant differences in fatality rates and case distribution across continents

## Model Results

| Model | Variables | R-squared | RMSE |
|-------|-----------|-----------|------|
| Model 1 | GDP | > 0.5 | Lower |
| Model 2 | GDP + Tests + Population + GDP per Capita | > 0.5 | Even Lower |

**Recommendation**: Model 2 is preferred due to multiple predictive factors and better fit, though model selection depends on business requirements.

## Usage

Run the R Markdown file (.Rmd) to execute the complete analysis pipeline:

```r
# Install required packages (if needed)
install.packages(c("tidyverse", "ggplot2", "caret", "GGally", "caTools", "lubridate"))

# Render the analysis
rmarkdown::render("Assignment3.Rmd")
```

## File Structure

```
├── Assignment3.Rmd          # Main analysis script
├── Covid19.csv              # COVID-19 cases data
├── Tests.csv                # Testing data
├── Recovered.csv            # Recovery data
├── Countries.csv            # Country metadata
└── README.md                # This file
```

## Ethical Considerations

This project incorporates data science ethics principles:
- **Data Privacy**: Proper handling of sensitive health information
- **Transparency**: Clear documentation of methodology and assumptions
- **Responsible Reporting**: Accurate representation of findings without data manipulation
- **Consent**: Emphasis on obtaining proper authorization before data usage

## Author Notes

This analysis covers the first wave of COVID-19 pandemic. For comprehensive understanding of later waves, additional data would be required from ongoing sources such as government health portals and international health organizations.

---

**Course**: Data Science Assignment 3  
**Date**: 2020  
**Status**: Completed University Assignment
