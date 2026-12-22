# Tesla Energy: Renewable Energy Curtailment, Net-Load Ramps & Utility-Scale Battery Sizing

### GridShift | Energy Analytics & Power BI Project

**Author:** Corneliu Jonathan  
**Technology:** Microsoft Power BI, Power Query, DAX  
**Analysis Period:** August – December 14, 2026  
**Data Sources:** California ISO (CISO) and EIA-930 hourly data

> **Disclaimer:** This is an independent data analytics case study using Tesla Energy and Megapack as business context. It is not sponsored by Tesla and does not represent Tesla's operational data or official recommendations.

---

## 📌 Project Overview

GridShift is an energy analytics project developed using Microsoft Power BI to examine electricity demand, renewable energy generation, net-load ramps, data quality, and utility-scale battery sizing.

The project explores how solar and wind generation align with electricity demand, identifies potential renewable energy surplus and deficit periods, investigates morning net-load ramp behaviour, and evaluates battery utility indicators.

The analysis is presented through four interactive Power BI dashboard pages.

## 🏢 Company Overview

Tesla, Inc. is an electric-vehicle and clean-energy company.

Its energy business develops products and services for energy generation, storage, and management. Tesla Megapack is a utility-scale battery storage system designed to store electricity and provide grid-scale energy capacity and power.

This project uses Tesla Energy and Megapack as the business context for studying renewable integration, grid flexibility, and battery sizing.

## ❗ Problem Statement

Variable renewable energy generation does not always align with electricity demand.

- **Potential Renewable Surplus:** Renewable generation may exceed electricity demand, creating energy that could potentially be stored.
- **Potential Energy Deficit:** Electricity demand may exceed renewable generation, creating a residual requirement for other energy sources.
- **Net-Load Ramps:** Changes in net load between consecutive hours can create operational challenges for the electricity grid.
- **Battery Sizing:** Understanding surplus, deficit, and ramp behaviour can support utility-scale battery power and energy-capacity planning.

The objective is to analyse these conditions using hourly electricity demand and renewable generation data.

## 🎯 Project Objectives

- Analyse hourly electricity demand and renewable generation.
- Identify potential renewable surplus and deficit periods.
- Examine morning net-load behaviour and ramp drivers.
- Validate hourly data completeness and duplicate records.
- Evaluate battery generation, SOC, and SOH indicators.
- Explore utility-scale battery power and energy-capacity planning scenarios.

## 💼 Business Questions

1. How does hourly electricity demand compare with solar and wind generation?
2. During which hours and months does renewable generation exceed demand?
3. When does electricity demand exceed renewable generation?
4. What are the maximum upward and downward morning net-load ramps?
5. Which months experience the strongest net-load ramp behaviour?
6. How reliable and complete are the hourly source records?
7. What battery power rating (MW) and energy capacity (MWh) could be considered?
8. What do battery SOC and SOH indicate about battery utilisation and condition?

## 📊 Data & Analysis Scope

| Category | Description |
|---|---|
| Demand Data | California ISO (CISO) hourly demand |
| Renewable Sources | Solar and wind generation |
| Data Context | EIA-930 hourly data |
| Analysis Period | August – December 14, 2026 |
| Time Coverage | 1:00 AM – 12:00 PM |
| Analysis Type | Hourly, monthly, and selected-day analysis |
| Data Preparation | Power Query Editor |
| Analytical Measures | DAX |
| Visualization | Microsoft Power BI |

## 🛠️ Tools & Technologies

- Microsoft Power BI
- Power Query Editor
- DAX (Data Analysis Expressions)
- MySQL
- Excel
- CISO / EIA-930 Energy Data

---

# 📈 Power BI Dashboards

## 1. Project Overview

[![Company Overview](screenshots/company_overview.webp)](https://1drv.ms/i/c/fb6f5f165ff2fc82/IQBwGkyID_JmSZEGvFKXe6dtAW9qyJme7edrrUL30nN0vvo?e=6c6KWS)

## 2. Demand & Renewable Generation Overview

This dashboard compares electricity demand with solar and wind generation.

**Key analysis:**
- Peak morning electricity demand.
- Total solar and wind generation.
- Total renewable contribution.
- Renewable share of demand.
- Monthly renewable generation comparison.
- Hourly demand and net-load patterns.
- Potential renewable surplus and deficit.

["C:\Users\acer\OneDrive\Desktop\GridShift_Tesla_Energy\Screenshot\Demand_Renewable_energy_overview_Dashboard_2.png"](https://1drv.ms/i/c/fb6f5f165ff2fc82/IQDcOCF7xcjpSorvtQ8nsmLoAWtXaL9lSOR8ehnqiJdaB4E?e=8ndM2Z)

### Key Displayed Results

| KPI | Result |
|---|---:|
| Peak Morning Demand | 5.69 MW |
| Morning Renewable Contribution | 90% |
| Calculated Renewable Surplus | 0 MWh |
| Maximum Deficit | 1.61 MWh |

*Figures are reproduced from the dashboard and require unit and measure-definition validation.*

## 3. Morning Net-Load & Ramp Driver

This dashboard investigates changes in net load between consecutive hours and highlights significant upward and downward ramp behaviour.

**Key analysis:**
- Maximum upward ramp.
- Maximum downward ramp.
- Average net-load ramp.
- Maximum morning net load.
- Top 10 morning ramp days.
- Selected-day hourly net-load analysis.
- Solar and wind contributions to ramp behaviour.

[![Morning Net Load and Ramp Driver](screenshots/morning_net_load_ramp.webp)](https://1drv.ms/i/c/fb6f5f165ff2fc82/IQBoM_rXBOcMTpYdyR8U0rYZAR_lnyksI8ilZAJvuC0W_zc?e=ApZ3fq)

### Key Displayed Results

| KPI | Result |
|---|---:|
| Maximum Upward Ramp | +19,199 |
| Maximum Downward Ramp | -6,623 |
| Average Ramp | 2,336.85 MW/hour |
| Maximum Morning Net Load | 49,959 MW |
| Ramp Days Above 1,000 MW/hour | 2 days |
| Selected Day | October 15, 2026 |

*Ramp units and differences between KPI values and selected-day insights require further validation.*

## 4. Data Quality & Validation

This dashboard evaluates the reliability and completeness of the hourly dataset.

**Key analysis:**
- Expected hourly records.
- Duplicate source records.
- Hourly data completeness.
- Missing record validation.
- Consecutive hourly pairs.
- Monthly data-quality comparison.

[![Data Quality and Validation](screenshots/data_quality_validation.webp)](https://1drv.ms/i/c/fb6f5f165ff2fc82/IQAMh8MlDSG3TIvDHKIPcQXxAWbOONPf5B4cfHVAsIk4mnY?e=P4ucn4)

### Key Displayed Results

| KPI | Result |
|---|---:|
| Expected Hourly Records | 144 |
| Duplicate Source Records | 10,305 |
| Reported Data Completeness | 70% |
| Reported Missing Records | 0 |
| Valid Consecutive Hourly Pairs | 144 |

*Completeness, missing-record, and duplicate-record definitions require reconciliation.*

## 5. Battery Utility & Sizing

This dashboard examines battery generation indicators, battery health, state of charge, and indicative energy-capacity planning.

**Key analysis:**
- Maximum battery generation.
- Average battery generation.
- Total battery generation.
- Peak discharge power.
- State of Health (SOH).
- State of Charge (SOC).
- Required-energy comparison.
- Battery reserve and dischargeable-capacity scenario.

[![Battery Utility and Sizing](screenshots/battery_utility_sizing.webp)](https://1drv.ms/i/c/fb6f5f165ff2fc82/IQBDotZ2rfcnQ61DSbtnANxvAVJ2955B1c-eR7TJv4kdQEc?e=4h3VkP)

### Key Displayed Results

| KPI | Result |
|---|---:|
| Maximum Battery Generation | 418 |
| Average Battery Generation | 161.34 MW |
| Total Battery Generation | 233,132 |
| Peak Discharge Power | 418 MW |
| State of Health (SOH) | 73.6% |
| State of Charge (SOC) | 83.60% |

### Battery Capacity Planning Scenario

The dashboard uses the following planning assumptions:

- Minimum SOC reserve: 20%.
- Dischargeable capacity: 80%.

These are scenario assumptions, not verified battery specifications.

A defensible battery sizing estimate requires chronological charge/discharge simulation, efficiency assumptions, power limits, SOC limits, and an explicit starting SOC.

---

## 📌 Business Value

The project provides an analytical framework to:

- Identify potential renewable energy available for storage.
- Quantify residual energy requirements during deficit periods.
- Highlight significant upward and downward net-load ramps.
- Understand monthly and hourly renewable generation patterns.
- Evaluate hourly data reliability before making operational decisions.
- Compare utility-scale battery power and energy-capacity scenarios.

## ⚠️ Limitations & Validation

The following areas require additional validation:

1. **Geographical Alignment:** Confirm compatibility between CISO demand and CAL/EIA-930 generation boundaries.
2. **Renewable Curtailment:** Potential renewable surplus does not automatically represent actual curtailed energy.
3. **Time Coverage:** The available dashboard data covers 1:00 AM–12:00 PM and does not establish evening or full-day ramp behaviour.
4. **Measurement Units:** Validate W, MW, MWh, MWh/hrs, and MW/hour.
5. **Ramp Calculations:** Reconcile KPI values with selected-day insights.
6. **Data Quality:** Reconcile completeness, missing records, expected records, valid pairs, and duplicate records.
7. **Battery Sizing:** Validate battery generation inputs and perform chronological battery simulation before making capacity recommendations.

## 🏁 Conclusion

GridShift combines renewable energy generation, electricity demand, morning net-load ramp analysis, data-quality validation, and battery utility indicators into a unified Power BI reporting solution.

The four dashboards provide insights into potential renewable surplus and deficit, hourly and monthly patterns, ramp drivers, and utility-scale battery planning considerations.

Further validation of geographical boundaries, measurement units, duplicate records, ramp calculations, and battery simulation is necessary before using the results for final battery investment decisions.

---

## 📂 Repository Structure

```text
GridShift-Tesla-Energy/
|
├── dataset/
|    ├── raw_data/
|    └── cleaned_data/
|
├── SQL/
|    └── gridshift_Energy_analysis.sql
|    
├── PowerBI/
|   └── gridshift_Energy_analysis.sql
|
├── screenshots/
|   ├── company_overview.webp
|   ├── demand_renewable_overview.webp
|   ├── morning_net_load_ramp.webp
|   ├── data_quality_validation.webp
|   └── battery_utility_sizing.webp
│
└── README.md
```

---

## 👨‍💻 Author

**Corneliu Jonathan**

Energy Analytics | Power BI | SQL | Data Analysis

**Project:** GridShift – Tesla Energy Analytics Case Study
