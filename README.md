# U.S. Consumer Price Index (CPI) Analysis

## Overview
This project explores historical trends in the U.S. Consumer Price Index (CPI) using publicly available data from the Bureau of Labor Statistics (BLS). The analysis focuses on overall inflation as well as key CPI components, highlighting long-term trends, category-specific behavior, and periods of economic disruption.

## Data Source
- **Bureau of Labor Statistics (BLS)**
- CPI data downloaded in Excel format
- Time range: **1950–present** NOTE: While the all-items CPI series extends back to 1950, CPI component indices (food, energy, and shelter) are only available starting in 1967 due to BLS data limitations. As a result, analyses begin in 1967.

## Objectives
The goals of this project are to:
- Visualize long-term inflation trends in the United States
- Compare overall CPI with major CPI components
- Examine volatility differences across categories
- Identify major inflation spikes using year-over-year changes
- Highlight the impact of major economic events such as the 2008 financial crisis and the COVID-19 pandemic
- Compare recent inflation levels to historical averages

## Visualizations Included
1. **Overall CPI Over Time**  
   Shows the long-term upward trend in U.S. consumer prices.

2. **Food vs Overall CPI**  
   Compares food price changes to overall inflation.

3. **Energy Price Volatility**  
   Highlights the high variability of energy prices relative to other CPI categories.

4. **Shelter Price Stability**  
   Demonstrates the gradual and consistent increase in housing-related costs.

5. **Inflation Spikes (Year-over-Year Change)**  
   Identifies periods of unusually high inflation using YoY CPI changes.

6. **2008 Financial Crisis and COVID-19 Periods**  
   Highlights CPI behavior during major economic disruptions.

7. **Recent Inflation vs Historical Average**  
   Compares post-2020 inflation rates to the long-term historical average.

## Methods
- Data processing and analysis performed using **Python**
- Libraries used:
  - `pandas` for data manipulation
  - `matplotlib` for visualization

## Key Findings
- CPI exhibits a clear long-term upward trend.
- Energy prices show significantly higher volatility than other CPI components.
- Shelter prices increase steadily with relatively low short-term fluctuation.
- Inflation spikes are rare but pronounced, especially following major economic events.
- Post-2020 inflation exceeds the historical average observed over most of the dataset.

## Repository Structure

├── data/
│   └── all_items.xlsx
│   └── energy.xlsx
│   └── food_beverage.xlsx
│   └── shelter.xlsx
├── notebooks/
│   └── cpi_analysis.ipynb
└── README.md