# Hospital Quality and Performance Analysis

## Project Overview

This healthcare analytics project evaluates hospital quality ratings, geographic performance, hospital characteristics, and data completeness using publicly available CMS Hospital General Information data.

An interactive four-page Power BI report was developed to analyze 5,435 hospitals and support data-driven healthcare quality assessment.

## Project Objectives

- Evaluate hospital quality ratings across states and territories.
- Compare ratings by hospital type, ownership, and emergency services.
- Identify geographic differences in hospital performance.
- Assess data quality, integrity, and rating completeness.
- Enable individual hospital analysis through interactive drillthrough.
- Compare individual hospital ratings against state and national benchmarks.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX
- Data Cleaning and Transformation
- Exploratory Data Analysis
- Data Validation
- Conditional Formatting
- Interactive Data Visualization
- Drillthrough and Filter Context

## Data Source

Centers for Medicare & Medicaid Services (CMS)

[Hospital General Information Dataset](https://data.cms.gov/provider-data/dataset/xubh-q36u)

- Total hospital records: 5,435
- Unique facility identifiers: 5,435
- Rating scale: 1–5 stars

## Data Cleaning and Preparation

- Validated facility identifiers for missing and duplicate values.
- Investigated repeated hospital names and confirmed distinct facility identifiers.
- Preserved leading zeros in facility identifiers and postal codes.
- Converted unavailable star ratings to null values.
- Corrected data types and resolved transformation errors.
- Standardized column names for reporting.
- Grouped hospital ownership categories using DAX.
- Retained unrated hospitals to preserve dataset completeness.

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Hospitals | 5,435 |
| Rated Hospitals | 3,166 |
| Unrated Hospitals | 2,269 |
| Average Star Rating | 3.21 |
| Rating Availability | 58.25% |
| Missing Rating Percentage | 41.75% |
| Five-Star Hospitals | 384 |
| Five-Star Hospitals Percentage | 12.13% |
| Low-Rated Hospitals | 857 |
| Low-Rated Hospitals Percentage | 27.07% |
| Duplicate Facility IDs | 0 |

Five-star and low-rated hospital percentages are calculated using rated hospitals as the denominator.

Low-rated hospitals are defined as hospitals receiving one or two stars.

## Dashboard Pages

### 1. Executive Overview

Provides a comprehensive overview of hospital distribution, quality ratings, ownership, hospital types, and emergency service availability.

![Executive Overview](screenshots/screenshots/screenshots/screenshots/01_Executive_Overview.png)

### 2. Hospital Quality Analysis

Compares hospital ratings across geographic locations, ownership groups, hospital types, and emergency service availability.

Includes an interactive hospital directory for facility-level drillthrough.

![Hospital Quality Analysis](screenshots/02_Hospital_Quality_Analysis.png)

### 3. Data Quality and Completeness

Evaluates missing ratings, facility identifier integrity, geographic reporting coverage, and hospital type reporting completeness.

Includes conditional formatting to highlight missing rating percentages.

![Data Quality and Completeness](screenshots/03_Data_Quality_and_Completeness.png)

### 4. Individual Hospital Profile

Provides facility-level analysis through interactive drillthrough using unique facility identifiers.

Includes:

- Dynamic hospital information
- Overall star rating
- Emergency service availability
- Rating availability status
- State and national benchmarks
- Dynamic performance insights

![Individual Hospital Profile](screenshots/04_Individual_Hospital_Profile.png)

### Missing Rating Validation

Validated the dashboard using an unrated hospital to ensure missing ratings were not incorrectly displayed as zero-star ratings.

![Missing Rating Validation](screenshots/05_Missing_Rating_Validation.png)

## Key Findings

- Only 58.25% of hospitals have available overall star ratings.
- Among rated hospitals, 12.13% received five stars, while 27.07% received one or two stars.
- Utah recorded the highest average rating of 4.24, while Mississippi recorded the lowest average of 2.33 among locations with at least 10 rated hospitals.
- Texas and California had the highest hospital counts, with 470 and 378 hospitals, respectively.
- Nonprofit hospitals represented 54.31% of the dataset.
- Acute Care Hospitals had 85.78% rating availability, compared with 28.86% for Critical Access Hospitals.
- Six hospital types had no available overall star ratings.
- Nonprofit hospitals had the highest rating coverage among ownership groups at 70.43%.
- Emergency services were available at 82.82% of hospitals.

## Advanced DAX Techniques

The project demonstrates the practical application of:

- CALCULATE
- DISTINCTCOUNT
- DIVIDE
- AVERAGE
- SWITCH
- SELECTEDVALUE
- HASONEVALUE
- REMOVEFILTERS
- ALLSELECTED
- ISBLANK
- COALESCE
- Variables and dynamic text calculations

These functions were used to develop KPIs, geographic benchmarks, dynamic hospital profiles, and filter-dependent performance insights.

## Data Quality Validation

- Verified unique facility identifiers.
- Reconciled hospital counts across dashboard pages.
- Validated rating availability and missing rating calculations.
- Tested rated and unrated hospital drillthrough.
- Verified state and national benchmark calculations.
- Tested visual interactions and navigation.
- Preserved missing values rather than assigning misleading numerical ratings.

## Recommendations

- Investigate reporting eligibility and rating footnotes before interpreting missing ratings.
- Prioritize further investigation of hospitals with low overall ratings.
- Evaluate geographic and hospital-type differences in reporting completeness.
- Consider sample sizes when comparing ownership groups.
- Incorporate additional clinical quality measures in future analysis.

## Limitations

- Missing ratings do not necessarily indicate poor hospital performance or regulatory noncompliance.
- Geographic rankings use a minimum threshold of 10 rated hospitals.
- Conditional formatting thresholds are analyst-defined, not official CMS performance standards.
- Comparisons are descriptive and are not risk-adjusted.
- Results represent the dataset snapshot used in this project.
- Observed differences do not establish causation or statistical significance.

## Project Files

- [Power BI Dashboard (.pbix)](Hospital_Quality_and_Performance_Analysis.pbix)
- [Dashboard Report (.pdf)](Hospital_Quality_and_Performance_Analysis.pdf)
- Dashboard screenshots

The PDF provides a static report preview. The PBIX file provides interactive functionality in Power BI Desktop.

## Skills Demonstrated

Healthcare Analytics | Business Intelligence | Power BI | DAX | Power Query | Data Quality | Data Validation | KPI Reporting | Benchmarking | Analytical Problem-Solving | Data Storytelling

## Author

**Ojeta R. Oke**

Data Analyst | Scientific and Laboratory Analytics Background

[LinkedIn](https://www.linkedin.com/in/ojeta-oke-198b956a/)

[GitHub Portfolio](https://github.com/lola1450-jpg)
