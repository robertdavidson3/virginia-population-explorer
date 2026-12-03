# Virginia Population & Demographic Explorer

An interactive Power BI analytics solution designed to explore, compare, and visualize demographic trends across Virginia using publicly available U.S. Census Bureau data.

## Project Overview

This project demonstrates an end-to-end business intelligence solution, from automated API data acquisition and transformation to dimensional modeling, advanced DAX calculations, and interactive geospatial visualization.


## Download the Interactive Power BI Report


[Download the Power BI Workbook (.pbix)](powerbi/Virginia%20Population%20%26%20Demographic%20Explorer.pbix)


### Getting Started

1. Download the Power BI workbook using the link above.
2. Open the file in Microsoft Power BI Desktop.
3. Explore the five interactive report pages using the integrated navigation buttons.
4. Use the reporting year and demographic metric selectors to explore the data.

The workbook includes imported Census data, allowing users to explore the report without obtaining an API key or refreshing the dataset.

### Refreshing the Data

To refresh the underlying Census data:

1. Obtain a free Census API key at:
   https://api.census.gov/data/key_signup.html
2. Open the workbook in Power BI Desktop.
3. Navigate to File > Options and settings > Data source settings.
4. Configure the Census API connection using Web API authentication and your personal API key.
5. Select Refresh.

API credentials are managed separately through Power BI's credential management system rather than hardcoded into the Power Query source code.

ArcGIS map functionality requires an internet connection and may be subject to organizational security settings.

The workbook is provided for educational, demonstration, and professional portfolio purposes.

## Key Features

- Direct integration with the U.S. Census Bureau API
- Historical demographic analysis from 2009–2024
- Interactive ArcGIS choropleth maps
- Dynamic demographic metric selection
- Dynamic Top 10 geographic rankings
- Five-year population and housing growth analysis
- Custom report tooltips
- Dynamic titles and conditional formatting
- Integrated report navigation
- Comprehensive data source and methodology documentation

## Dashboard Preview

### Demographic Overview

![Demographic Overview](screenshots/demographic-overview.png)

### County & City Explorer

![County and City Explorer](screenshots/county-city-explorer.png)

### Census Place Explorer

![Census Place Explorer](screenshots/census-place-explorer.png)

### ZCTA Explorer

![ZCTA Explorer](screenshots/zcta-explorer.png)

### Data Sources & Methodology

![Data Sources and Methodology](screenshots/data-sources-methodology.png)

## Geographic Coverage

| Geography | Reporting Years |
|---|---|
| Virginia Statewide | 2009–2024 |
| Counties and Independent Cities | 2009–2024 |
| Census Places | 2009–2024 |
| ZIP Code Tabulation Areas (ZCTAs) | 2022–2024 |

## Technical Architecture

The solution uses a centralized star schema to support consistent calculations and efficient filtering across multiple geographic levels.

![Semantic Model](screenshots/semantic-model.png)

### Data Engineering

- Reusable Power Query API functions
- Historical data acquisition
- Consolidation of multiple geographic datasets
- Standardized data types and column structures
- Census GEOID-based geographic identification
- Invalid estimate handling
- API credential management

### Semantic Modeling

- Centralized demographic fact table
- Dedicated geography and reporting year dimensions
- One-to-many relationships
- Single-direction cross-filtering
- Centralized DAX measure library
- Field parameters for dynamic metric selection

## Demographic Metrics

- Total Population
- Five-Year Population Growth (%)
- Total Housing Units
- Five-Year Housing Growth (%)
- Median Age
- Median Household Income

## Technologies Used

- Microsoft Power BI Desktop
- Power Query (M)
- Data Analysis Expressions (DAX)
- REST API Integration
- JSON Data Processing
- ArcGIS for Power BI
- Dimensional Data Modeling

## Data Sources

- [U.S. Census Bureau API](https://www.census.gov/data/developers.html)
- American Community Survey (ACS) 5-Year Estimates
- 2020 Census ZCTA-to-County Relationship File

## Data Limitations

- ACS values represent five-year survey estimates.
- Historical geographic boundaries may change.
- Household income comparisons are not adjusted to a common year's dollars.
- ZCTA boundaries may extend beyond Virginia.
- Five-year growth metrics are unavailable for ZCTAs due to limited historical coverage.
- Margins of error are not included.
- Some Census geographic identifiers may not match available ArcGIS boundaries.

## About This Project

This independently developed portfolio project showcases business intelligence, data engineering, demographic analysis, semantic modeling, and geospatial visualization capabilities.

All underlying demographic data is publicly available through the U.S. Census Bureau. No proprietary or confidential organizational data is used.

Developed by Robert Davidson.
