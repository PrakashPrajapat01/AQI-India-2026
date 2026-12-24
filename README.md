# AQI India 2026 | Air Quality Monitoring & Comparative Analysis

An end-to-end Data Analytics project focused on analyzing air quality across six major Indian cities using API integration, Python, DuckDB, PostgreSQL, SQL and Power BI.

The project transforms millions of raw air quality observations into structured datasets and meaningful insights through data cleaning, SQL-based transformations, AQI calculations and interactive visualizations.

## Project Overview

The project covers six major Indian cities:

- Delhi
- Mumbai
- Bengaluru
- Hyderabad
- Jaipur
- Kolkata

**Data Source:** XKDR API  
**Data Coverage:** January 1 – November 8, 2026

## Project Statistics

| Metric | Count |
|---|---:|
| Cities Analyzed | 6 |
| Monitoring Stations | 133 |
| Raw API Records | 66.7 Million+ |
| Cleaned Records | 13,279,147 |
| Pollutants Analyzed | 7 |
| Station-Day Records | 33,163 |
| Valid AQI Records | 30,997 |

### Monitoring Stations

- CPCB Monitoring Stations: 130
- US Embassy Monitoring Stations: 3

### Pollutants Analyzed

1. PM2.5
2. PM10
3. NO2
4. SO2
5. CO
6. Ozone
7. NH3

## Technology Stack

| Technology | Application |
|---|---|
| XKDR API | Data Collection |
| Python | Data Cleaning and Preprocessing |
| DuckDB | Large-Scale Data Processing |
| Parquet | Data Storage |
| PostgreSQL | Database Management |
| SQL | Data Transformation and Analysis |
| Power BI | Dashboard Development |
| DAX | Analytical Measures |

## Project Workflow

### 1. API Data Collection

- Collected air quality observations through the XKDR API.
- Retrieved monthly datasets.
- Integrated monitoring station and pollutant-level observations.

### 2. Python – Data Cleaning

- Processed millions of raw records.
- Handled missing and duplicate observations.
- Filtered seven required pollutants.
- Prepared structured datasets for database loading.

### 3. DuckDB – Data Processing

- Processed monthly Parquet datasets.
- Performed large-scale data operations.
- Prepared cleaned datasets for PostgreSQL.

### 4. PostgreSQL & SQL – Data Analysis

Created analytical tables and views:

- aqi_pollutants
- aqi_24h_subindex
- aqi_8h_subindex
- aqi_daily_final
- aqi_monthly_city
- aqi_pollutant_dominance
- dim_city
- dim_date
- dim_pollutant
- dim_station

SQL operations included:

- Data aggregation and transformation.
- AQI sub-index calculations using CPCB-style breakpoints.
- Daily and monthly AQI calculations.
- City-wise and station-wise analysis.
- Pollutant dominance analysis.

### 5. Power BI – Dashboard Development

Developed an interactive dashboard with eight pages:

1. Comparative Overview
2. Delhi Analysis
3. Mumbai Analysis
4. Jaipur Analysis
5. Bengaluru Analysis
6. Kolkata Analysis
7. Hyderabad Analysis
8. Key Insights

## Dashboard Preview

### 01. Overview

![Overview](<AQI 2026 SS/C 01 - Overview.png>)

### 02. Delhi

![Delhi](<AQI 2026 SS/02 - Delhi.png>)

### 03. Mumbai

![Mumbai](<AQI 2026 SS/03 - Mumbai.png>)

### 04. Jaipur

![Jaipur](<AQI 2026 SS/04 - Jaipur.png>)

### 05. Bengaluru

![Bengaluru](<AQI 2026 SS/05 - Bengluru.png>)

### 06. Kolkata

![Kolkata](<AQI 2026 SS/06 - Kolkata.png>)

### 07. Hyderabad

![Hyderabad](<AQI 2026 SS/07- Hydrabad.png>)

### 08. Key Insights

![Key Insights](<AQI 2026 SS/08 - Key Insights.png>)

## Key Analytical Findings

- Delhi recorded the highest average estimated AQI at approximately 179.6.
- Jaipur recorded approximately 120.7.
- Kolkata recorded approximately 87.8.
- Bengaluru recorded approximately 87.5.
- Mumbai recorded approximately 77.0.
- PM10 emerged as a dominant pollutant in multiple cities, including Delhi, Mumbai and Bengaluru.

## AQI Calculation Methodology

AQI was calculated using pollutant-specific CPCB-style breakpoints.

The methodology included:

- 24-hour pollutant sub-index calculations.
- 8-hour pollutant sub-index calculations where applicable.
- Station-level daily AQI aggregation.
- Selection of the maximum pollutant sub-index as the estimated AQI.

These are calculated estimates for analytical comparison, not official published AQI values.

## Skills Demonstrated

API Integration | Python | Data Cleaning | DuckDB | PostgreSQL | SQL | Data Transformation | Data Modeling | DAX | Power BI | Data Visualization | Exploratory Data Analysis

## Project Limitations

- Data coverage is January 1 to November 8, 2026, not the complete calendar year.
- Missing observations and monitoring station availability may affect daily calculations.
- AQI values represent calculated estimates based on CPCB-style breakpoint methodology.

## Project Objective

The objective of this project is to demonstrate an end-to-end Data Analytics workflow, from API-based data collection and large-scale data processing to SQL analysis and interactive Power BI reporting.

This project provided practical experience in handling millions of records and transforming raw environmental data into meaningful analytical insights.

---

**Project Type:** End-to-End Data Analytics  
**Domain:** Environmental Data Analysis  
**Tools:** Python, DuckDB, PostgreSQL, SQL, Power BI  
**Data Period:** 2026 (January 1 – November 8)
