# Berlin Public Transport Accessibility Analysis

### A Spatial, Temporal and Transfer-Aware Analysis Using VBB GTFS Data

## Project Overview

A data-driven investigation of public transport accessibility across Berlin's 97 localities using scheduled transport data.

The project goes beyond traditional infrastructure analysis to investigate how geographical location, service availability, journey duration and transfer opportunities influence the number of reachable destinations.

## Research Objectives

- Analyse public transport network structure and scheduled service patterns.
- Develop a structured and validated PostgreSQL database.
- Implement a timetable-based accessibility routing model.
- Identify geographical and temporal accessibility disparities.
- Evaluate transfer dependency and accessibility sensitivity.
- Identify evidence-informed opportunities for transport improvements.

## Dataset Overview

| Metric | Count |
|---|---:|
| GTFS stop records | 42,419 |
| Route records | 1,282 |
| Trip definitions | 258,160 |
| Stop-time records | 5,741,297 |
| Consolidated VBB stations | 13,580 |
| Consolidated Berlin stations | 3,083 |
| Berlin localities analysed | 97 |
| Sampled origin stations | 291 |
| Temporal scenarios | 6 |
| Journey time budgets | 4 |
| Final temporal analysis records | 6,984 |

## Technology Stack

| Technology | Application |
|---|---|
| Python | Data processing and routing |
| Pandas & NumPy | Data transformation and analysis |
| PostgreSQL | Database management and analytical queries |
| pgAdmin | Database administration |
| Jupyter Notebook | Research and implementation |
| Matplotlib & Plotly | Charts and interactive visualisations |
| GTFS | Public transport timetable data |
| GeoJSON & ALKIS | Geospatial analysis |

## Methodology

1. GTFS data ingestion and preprocessing.
2. PostgreSQL database integration and validation.
3. Exploratory data analysis.
4. Geographical station consolidation.
5. Locality-based origin station selection.
6. Direct and one-transfer accessibility modelling.
7. Spatial and temporal accessibility comparison.
8. Sensitivity analysis and model validation.
9. Research output generation.

The accessibility model evaluates unique destination stations reachable within 15, 30, 45 and 60 minutes, allowing at most one transfer.

## Key Findings

| Research finding | Result |
|---|---:|
| Average direct reachability | 96.93 stations |
| Average reachability with up to one transfer | 754.88 stations |
| Transfer-enabled reachability multiplier | 7.79× |
| Highest locality accessibility — Mitte | 2,020.33 stations |
| Lowest — Müggelheim and Schmöckwitz | 144.33 stations |
| Geographical accessibility disparity | Approximately 14× |
| Average Sunday accessibility reduction | 23.23% |
| Highest Sunday reduction — Grünau | 55.09% |
| Average transfer sensitivity loss | 4.19% |

Baseline reachability figures refer to the weekday morning scenario with a 60-minute journey budget. Transfer sensitivity was evaluated across 12 selected stations.

## Research Highlights

### Spatial Accessibility

Significant differences exist between central and peripheral localities. Accessibility also varies considerably between sampled origin stations within individual localities.

### Transfer-Aware Routing

Allowing one transfer substantially increases the number of reachable destinations compared with direct journeys.

### Temporal Accessibility

Accessibility changes across weekdays, weekends and different departure times. Sunday morning accessibility is considerably lower on average, although some localities exhibit improvements.

### Station Consolidation

An improved station consolidation methodology was developed to reduce inconsistencies arising from individual platform identifiers and incomplete parent-station relationships.

## Validation

The routing framework passed all 652 recorded validation checks:

- 291 baseline consistency checks.
- 7 temporal integrity checks.
- 306 independent direct-routing destination and arrival-time comparisons.
- 48 transfer-routing consistency checks.

These checks demonstrate internal consistency and specific agreement with independent timetable calculations, rather than guaranteed real-world accuracy.

## Research Outputs

The project includes:

- Jupyter Notebook implementation.
- Processed research datasets.
- Accessibility rankings.
- Geographical accessibility maps.
- Interactive visualisations.
- Temporal accessibility comparisons.
- Transfer dependency and sensitivity results.
- Validation datasets.
- Research report and presentation.

## Limitations

- Analysis uses scheduled timetables rather than real-time operations.
- Passenger demand and ridership are not included.
- Routing supports a maximum of one transfer.
- Origin selection is activity-based rather than population-weighted.
- Transfer walking times are estimated.
- Individual real-world journeys have not been independently validated.
- Reachability measures station destinations rather than access to specific jobs, services or residential addresses.

## Future Scope

- Real-time GTFS integration.
- Multiple-transfer routing.
- Pedestrian network integration.
- Population-weighted accessibility.
- Delay and disruption analysis.
- External journey-planner validation.
- Interactive public transport analytics dashboard.
- Accessibility assessment for essential services.

## Data Sources

- VBB — Berlin-Brandenburg Public Transport GTFS data.
- Berlin ALKIS — Official locality boundaries.
- GTFS Schedule Reference — https://gtfs.org/documentation/schedule/reference/

Original source datasets remain subject to their respective licensing and attribution requirements.

## Academic Context

Developed as a Data Science academic research project at the University of Europe for Applied Sciences — Innovation Hub Potsdam.

## Conclusion

Public transport accessibility extends beyond the availability of nearby infrastructure. Geographical location, scheduled service patterns and transfer connectivity jointly shape the destinations reachable within a given journey time.

This project provides a reproducible analytical foundation for investigating these differences and identifying priorities for further public transport research.
