# Identifying High-Risk Crash Factors in Victoria (2021–2025)

## Project Overview

This project analyses Victorian road crash data from 2021 to 2025 to identify key factors contributing to crash frequency and severity.

The analysis focuses on understanding how speed zones, time patterns, environmental conditions, road characteristics, vehicle involvement, and vulnerable road users influence crash outcomes.

Using data visualisation and dashboard storytelling techniques in Tableau, the project transforms complex crash data into actionable insights that support evidence-based road safety decision-making.

The findings provide recommendations that can help reduce crash severity, minimise fatalities and serious injuries, and improve overall road safety across Victoria.

---

## Business Problem

Road crashes continue to be a major public safety concern in Victoria.

Government agencies and road safety authorities require reliable insights to understand:

* When crashes are most likely to occur
* Where high-risk locations are concentrated
* Which factors contribute most to severe crash outcomes
* Which road users are most vulnerable

Without data-driven analysis, it is difficult to prioritise safety initiatives and allocate resources effectively.

---

## Project Objectives

The primary objectives of this project are to:

* Identify factors associated with high-severity crashes
* Analyse crash patterns across time, location, and road conditions
* Understand the impact of environmental and road-related factors
* Identify vulnerable road user groups
* Provide actionable recommendations for road safety improvements
* Support evidence-based decision-making through interactive visualisations

---

## Dashboard Purpose

The Tableau dashboard was designed to:

1. Present crash trends and severity patterns in a visual and intuitive format.
2. Enable stakeholders to explore factors influencing crash outcomes.
3. Highlight high-risk periods, locations, and road conditions.
4. Support road safety planning and intervention strategies.
5. Communicate analytical findings through a structured data storytelling approach.

---

## Dashboard Preview


### Overview Dashboard

![Overview Dashboard](images/overview_dashboard.png)

### Speed and Time Analysis

![Speed and Time Analysis](images/speed_time_analysis.png)

### Environmental and Road Conditions

![Environmental Conditions](images/environmental_conditions.png)

### Vehicle Count, Location and User Vulnerability

![User Vulnerability Analysis](images/user_vulnerability.png)

### Conclusion

![Conclusion Dashboard](images/conclusion.png)

---

## Tools and Technologies Used

### Data Analysis & Visualisation

* Tableau Public Desktop
* Microsoft Excel
* Microsoft PowerPoint

### Data Preparation

* TRIM()
* CLEAN()
* Find & Replace
* Data Standardisation

### Documentation

* PowerPoint Presentation
* GitHub Documentation

---

## Data Source

### Dataset

**Victorian Road Crash Data (2021–2025)**

### Source

* DataVic Open Data Platform
* VicRoads Open Data Resources

### Data Type

Publicly available government crash records containing:

* Crash severity
* Date and time
* Speed zones
* Lighting conditions
* Road geometry
* Vehicle involvement
* Road user information
* Regional location details

---

## Data Cleaning and Preparation

The following data quality checks were performed:

| Activity                     | Status    |
| ---------------------------- | --------- |
| Backup Creation              | Completed |
| Row and Column Validation    | Completed |
| Duplicate Removal            | Completed |
| Text Standardisation         | Completed |
| Case Consistency Checks      | Completed |
| Space and Character Cleaning | Completed |
| Speed Zone Standardisation   | Completed |
| Missing Value Review         | Completed |

### Key Transformations

* Standardised text fields using consistent formatting.
* Removed leading and trailing spaces using TRIM().
* Removed non-printing characters using CLEAN().
* Converted speed zone values into standard numeric format.
* Replaced invalid speed values with blanks.
* Reviewed dataset for duplicate records and inconsistencies.

---

## Dashboard Structure

### 1. Introduction

Provides project background, business problem, objectives, and analysis scope.

### 2. Overview

Key metrics include:

* Total Crashes
* Fatalities
* Serious Injuries
* Severity Rate

### 3. Impact of Speed and Time Patterns on Crash Severity

Analyses:

* Crash frequency by hour
* Crash frequency by day
* Peak traffic periods
* High-risk speed zones

**Key Finding**

Peak commuting hours significantly increase crash risk, particularly in urban environments.

### 4. Impact of Environmental and Road Conditions on Crash Severity

Analyses:

* Lighting conditions
* Road geometry
* Intersection types
* Environmental factors

**Key Finding**

Poor visibility and complex road layouts contribute to more severe crashes.

### 5. Impact of Vehicle Count, Location, and User Vulnerability on Crash Severity

Analyses:

* Vehicle involvement
* Geographic crash distribution
* Vulnerable road users
* Urban versus regional crash patterns

**Key Finding**

Motorcyclists, bicyclists, and pedestrians experience disproportionately higher injury rates.

### 6. Conclusion and Recommendations

Summarises major findings and recommended safety interventions.

---

## Key Metrics Included

### Crash Metrics

* Total Crashes
* Fatal Crashes
* Serious Injury Crashes
* Crash Severity Percentage

### Time-Based Metrics

* Crashes by Hour
* Crashes by Day of Week
* Peak Traffic Risk Periods

### Speed Metrics

* Crashes by Speed Zone
* Severity by Speed Zone

### Environmental Metrics

* Lighting Conditions
* Road Geometry
* Intersection Types

### User Vulnerability Metrics

* Pedestrian Crashes
* Bicycle Crashes
* Motorcycle Crashes
* Multi-Vehicle Crashes

### Location Metrics

* Regional Distribution
* Urban Concentration Analysis

---

## Key Findings

### Speed and Time

* Crash frequency peaks during weekday commuting periods.
* High traffic density increases crash risk.

### Environmental Conditions

* Dark conditions without street lighting show higher crash severity.
* Intersections remain major crash hotspots.

### Road Users

* Vulnerable road users face significantly higher injury risks.
* Urban areas account for the highest concentration of crashes.

### Vehicle Involvement

* Multi-vehicle crashes tend to result in greater severity.

---

## Recommendations

Based on the analysis, the following actions are recommended:

1. Improve traffic management during peak hours.
2. Enhance street lighting in high-risk locations.
3. Implement targeted speed control measures.
4. Increase protection for vulnerable road users.
5. Improve safety measures at intersections.
6. Continue monitoring high-risk locations using data-driven approaches.

---

## Legal and Ethical Considerations

This project follows responsible data analysis practices.

### Privacy

* Dataset is fully anonymised.
* No personally identifiable information is included.

### Transparency

* Data sources and assumptions are documented.
* Data transformations are explained.

### Bias Awareness

* Findings are interpreted cautiously.
* Limitations of the dataset are acknowledged.

### Compliance

The project aligns with:

* Privacy Act 1988 (Australia)
* Australian Privacy Principles (APPs)
* Victorian Data Sharing Act 2017
* Road Safety Act 1986 (Victoria)
* DataVic Access Policy

---

## Challenges and Assumptions

### Challenges

* Large dataset requiring extensive cleaning and standardisation.
* Variations in text formatting across fields.
* Missing and non-standard speed zone values.
* Potential under-reporting or reporting delays.

### Assumptions

* Publicly released crash data is accurate and reliable.
* Recorded crash severity classifications are correct.
* Geographic and environmental information is complete.

---

## Future Improvements

### Advanced Analytics

* Predictive crash severity modelling
* Risk scoring models
* Machine learning classification

### Dashboard Enhancements

* Interactive geographic mapping
* Drill-through functionality
* Dynamic filtering and segmentation

### Additional Data Sources

* Weather data integration
* Traffic volume data
* Road infrastructure data
* Population and demographic data

---

## Repository Structure

```text
Victoria-Crash-Analysis-Tableau/
│
├── README.md
├── data/
│   └── Victorian_Road_Crash_Data.csv
│
├── tableau/
│   └── Victoria_Crash_Analysis_Dashboard.twbx
│
├── presentation/
│   └── Final_Project_Presentation.pptx
│
├── images/
│   ├── overview_dashboard.png
│   ├── speed_time_analysis.png
│   ├── environmental_conditions.png
│   ├── user_vulnerability.png
│   └── conclusion.png
│
└── docs/
    └── Project_Report.pdf
```

---

## Author

**Shanika Kodithuwakku**

Data Analyst | Business Analyst | Senior Software Test Engineer

📍 Melbourne, Australia

### Project Context

This project was developed as the **completion project for the RMIT Business Analytics and Visualisation Program**.

**Course:** RMIT Business Analytics and Visualisation  
**Cohort:** DAT106-2026-JANA-ClassA

The project demonstrates the practical application of data analysis, data cleaning, data visualisation, dashboard development, data storytelling, and business insight generation using Tableau.

### Connect with Me

- LinkedIn: [Shanika Kodithuwakku](https://www.linkedin.com/in/shanikak)
- GitHub: [shanikak](https://github.com/shanikak)

---

## Project Resources

- `tableau/` – Tableau packaged workbook
- `data/` – Dataset used for the analysis
- `images/` – Dashboard screenshots
- `presentation/` – Final project presentation

---

## Tableau Dashboard

The interactive Tableau dashboard is included in this repository as a packaged Tableau workbook (`.twbx`).

**Workbook:** `tableau/Victoria_Crash_Analysis_Dashboard.twbx`

Dashboard screenshots are also available in the `images/` folder.

> **Note:** The dashboard is currently available as a downloadable Tableau workbook. A Tableau Public link may be added in the future.

---

## ATS Keywords

Tableau, Data Analysis, Data Cleaning, Data Visualisation, Exploratory Data Analysis (EDA), Road Safety Analysis, Crash Analysis, Trend Analysis, Data Storytelling, Dashboard Development, Business Insights, Stakeholder Reporting, Business Intelligence, Microsoft Excel, Tableau Dashboard, GitHub Portfolio

---

## License

This project is for educational and portfolio purposes only.
