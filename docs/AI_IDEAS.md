# Artificial intelligence and the future of public mobility

A forward-looking overview of plausible applications, the computational mechanisms behind them, and their implications for public administration. These examples are not claims about the existing use of AI by the three reference platforms.

| Application | Data and computational method | Potential public value | Critical evaluation |
|---|---|---|---|
| Arrival and delay forecasting | Historical trips and recent delays; regression, gradient boosting or temporal models | More reliable journey information | Error and uncertainty by route, time and operating conditions |
| Transfer-risk estimation | Distribution of arrival times, walking distances and connection requirements; probabilistic modelling | Better informed connections | Calibration, accessibility assumptions and missed-connection outcomes |
| Disruption detection | Headway and service-update time series; anomaly detection or change-point methods | Earlier identification of emerging problems | False alarms, missing telemetry, human verification |
| Demand prediction | Aggregated ridership, calendars, network data; time-series forecasting | Evidence for service planning | Seasonal shifts, sparse records, equitable treatment of low-demand areas |
| Digital twins | Network geometry, schedules and agent-based simulations; optional learned components | Scenario-based policy analysis | Sensitivity to assumptions, independent validation and transparent trade-offs |
| Generative AI assistance | Structured queries or retrieval over authoritative service information | Accessible, multilingual explanations | Grounded citations, current timestamps, misinformation and escalation |
| Accessibility analysis | Network paths, travel times and accessibility constraints; spatial analysis | Identify unequal access to opportunities | Represent disability-related barriers and underserved populations |
| Predictive maintenance | Sensor histories and inspection records; failure-risk modelling | Improved asset reliability | False negatives, inspection quality and human safety oversight |

## Where AI adds value — and where it does not

Displaying a vehicle using GPS or interpolating a position between timed stops does not inherently require machine learning. Deterministic models, routing algorithms, caching and GIS are already powerful. AI becomes relevant where uncertainty, patterns or future conditions must be estimated and where empirical evaluation shows an improvement over simpler alternatives.

For example, to evaluate an arrival-delay model, a reasonable baseline is persistence of the latest reported delay. A more complex model can be compared on later, held-out service dates using actual arrival observations, error distributions and interval coverage. Do not evaluate a prediction solely against a location derived from the same interpolation algorithm.

## Governance implications

Prediction can shift mobility management from reactive toward anticipatory administration. However, forecasts reflect past data and can systematically underserve poorly recorded routes. A service-allocation algorithm may favour heavily observed, profitable or high-demand corridors at the expense of social accessibility if those objectives are not explicitly represented.

The evidence requirements should reflect the intended function: informational estimates, planning tools and safety-related interventions are not interchangeable. Preserve provenance, monitor model performance, allow human review and provide alternatives during degraded operation. See [digital governance](GOVERNANCE.md) for the institutional perspective.
