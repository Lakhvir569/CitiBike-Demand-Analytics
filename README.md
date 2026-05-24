# Citi Bike Demand Analytics

**Type:** Team Project

## Overview
Analyzed 2019 Citi Bike trip data to prove that subscriber demand is structurally stable and operationally predictable, then built an interactive Power BI dashboard enabling the operations team to shift from reactive rebalancing to predictive pre-positioning.

## Problem
Citi Bike's operations team was rebalancing bikes reactively — moving them after demand had already peaked rather than before. This created stockouts at high-demand commuter stations during the busiest hours of the day.

## Analysis
- Analyzed trip data across station locations, time of day, user type (subscriber vs. casual), and weather conditions
- Identified predictable subscriber demand peaks at **7-9 AM** and **5-7 PM** on weekdays, accounting for ~30% of total weekly trips
- Subscribers drive ~85% of rides year-round and up to 97% during adverse weather
- Morning peak: Lower Manhattan exports bikes to Midtown. Evening peak: flow reverses. The same stations drive this imbalance every single weekday

## Station-Level Diagnostics
- **8 Ave & W 31 St**: high-risk station — bikes drain sharply between 6-9 AM creating stockout risk before peak commuters arrive
- **Broadway & E 14 St**: smoother net flow, lower stockout risk
- Some weekday hub stations exceed **120 net trips** during peak hours, making dock congestion a parallel risk

## Dashboard
Built an interactive Power BI dashboard for the Director of Operations persona, filterable by station, date, time, weather, and user type. Proposed **Peak Subscriber Coverage** and **Net Flow Imbalance** as core operational KPIs.

## Key Findings
| Metric | Value |
|---|---|
| Morning demand peak | 7-9 AM weekdays |
| Evening demand peak | 5-7 PM weekdays |
| Share of weekly trips in peak hours | ~30% |
| Max net trips at peak hub stations | 120+ |
| Subscriber share of rides | ~85% (up to 97% in bad weather) |

## Tech Stack
`Power BI` `Python` `Data Analysis` `Dashboard Design` `Sensitivity Analysis`

## Files
- `CitiBike_Final_Presentation.pptx` — Full project presentation
- `CitiBike_Dashboard_Screenshot.png` — Power BI dashboard preview
