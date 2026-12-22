# Tesla Energy | Renewable Generation, Morning Net-Load Ramps & Battery Sizing

**Author:** Corneliu Jonathan  
**Industry:** Electric utilities, renewable integration, and utility-scale battery energy storage (BESS)  
**Tools:** Power BI, Power Query, and DAX; MySQL for the proposed reproducible validation workflow

> Independent portfolio project. Tesla Energy and Megapack provide business context; this is not a Tesla-sponsored analysis and does not use Tesla operating data.

## Problem statement

Hourly electricity demand and renewable generation do not always move together. Grid planners need to know when demand remaining after solar and wind rises quickly, what drove the change, and whether the source records are complete enough to support a battery sizing scenario. This project compares hourly demand, solar, and wind, decomposes morning ramps, and documents the checks required before making a sizing recommendation.

## Data sources and scope

| Source | Variables | Scope |
|---|---|---|
| [U.S. EIA-930 Hourly Electric Grid Monitor](https://www.eia.gov/electricity/930-content/about.html) | Actual demand, solar net generation, and wind net generation | Public hourly balancing-authority observations; verify that all fields use the same California ISO footprint (`CISO`) before joining or comparing |
| Battery scenario inputs | Power limit (MW), usable capacity (MWh), efficiency, starting state of charge, and reserve | Analyst assumptions, not Tesla telemetry or verified product specifications |

The project presentation documents **August through December 14, 2026**, with reporting limited to **1:00 a.m.–12:00 p.m.** The results do not establish evening ramps or full-day patterns. Negative net load is not evidence of actual renewable curtailment; measuring curtailment requires a separate observed series.

## Business questions and dashboards

| Power BI page | Business question | Visuals and indicators |
|---|---|---|
| **Demand & Renewable Generation Overview** | When are demand and renewable generation highest, and how does each source contribute? | KPI cards for peak demand and renewable contribution; hourly demand/generation/net-load trends; monthly comparison; month-by-hour matrix |
| **Morning Net-Load & Ramp Driver** | Which observed days had the steepest morning ramps, and did demand, solar, or wind drive them? | Upward and downward ramp cards; hourly profile; ranked bar chart; recommended signed contribution waterfall |
| **Data Quality & Validation** | Are the hourly records and consecutive pairs complete enough to trust the results? | Coverage, missing-hour, duplicate-key, and valid-pair cards; monthly issue chart; daily validation matrix |
| **Battery Utility & Sizing** | Under stated assumptions, is available charging energy, power, or usable capacity the binding constraint? | Scenario comparison, power versus capacity indicators, and proposed state-of-charge trajectory |

## Dashboard screenshot — illustrative design mockup

![Power BI layout mockup: KPI cards, ranked bar chart, contribution waterfall, and scatter plot](screenshots/evening-ramp-design-mockup.png)

The image is an earlier **evening-ramp design mockup**, not a screenshot of the completed morning dashboard. Its numbers and branding are illustrative. For the project shown in the presentation, rename the page **Morning Net-Load & Ramp Driver** and replace the sample values with validated measures. The Power BI `.pbix` was not supplied and is not included.

## Calculation and validation

```text
Net load (MW) = Demand − Solar generation − Wind generation
Ramp (MW/hour) = (Current net load − Previous net load) / 1 hour
Ramp drivers = Change in demand − Change in solar − Change in wind
```

1. Preserve the original EIA-930 export in `raw_eia930_balance`. Record the source file and import timestamp.
2. Build `fact_grid_hour` with a unique key on balancing authority and UTC hour ending. Assign California local time for reporting, and derive average MW from interval MWh where required.
3. Compare observed hours to an expected-hour calendar in `vw_grid_quality_daily`. Separate missing rows, incomplete values, and duplicate source keys; do not replace missing generation with zero.
4. Compute ramps only between observations exactly one hour apart. Verify that the three signed drivers sum to the selected ramp. Apply the reporting-window filter consistently.
5. Reconcile the presentation’s displayed units, ramp totals, duplicates, and coverage before publishing findings. Do not treat displayed state of charge or state of health as measured battery conditions without a verified telemetry source.
6. Before sizing a battery, simulate dispatch chronologically with charge and discharge limits, efficiency, and state-of-charge bounds. Report power in MW and energy in MWh separately.

## Included files

- `README.md` — project documentation in Markdown.
- `screenshots/evening-ramp-design-mockup.png` — illustrative dashboard image embedded above.
- `Tesla_Energy_Project_HR (1).pptx` — supplied presentation describing the four dashboard pages and outstanding validation checks.
