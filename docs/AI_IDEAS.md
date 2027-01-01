# AI experiments for public transport

**Research principle:** always compare AI models with interpretable baselines, preserve timestamps and separate observed from estimated targets.

| Idea | Input | Baseline | Potential model | Evaluation |
|---|---|---|---|---|
| Arrival-delay prediction | GTFS-RT trip updates + historical travel times | Current reported delay | LightGBM / XGBoost | MAE, p90 error, interval coverage |
| Transfer risk | Predicted arrival distributions, footpaths, platforms | Transfer buffer rule | Probability model / gradient boosting | Brier score, calibration |
| Incident detection | Headway distribution, last valid observations | Threshold deviations | Isolation Forest / change-point | Precision, recall, false alarms |
| Demand forecasts | Public aggregate boardings and events | Seasonal moving average | Time-series regressors | Rolling-origin MAE |
| Route explanation assistant | Queryable routes/stops/alerts | Structured route filters | Retrieval-grounded language model | Factual accuracy, citations |
| Accessibility audit | Walk network, lifts, timetables, barriers | Isochrones | Scenario/risk model | Coverage by demographic/geographic area |
| Synthetic digital twin | Historical GTFS and incidents | Deterministic replay | Agent-based / simulation | Fidelity to observed distributions |
| Timetable optimisation | Infrastructure capacity, demand, headways | Rule-based schedule | Constrained optimisation / RL | Delay, missed connections, fairness |

## The best first experiment: robust delay prediction
1. Select one operator and record enough history legally; distinguish scheduled, reported and observed actual times.
2. Establish naive persistence baseline: future delay = latest observed delay.
3. Split by **time**, not by random trip rows, and group repeated vehicles to avoid data leakage.
4. Add time of day, segment, route, recent headway and prior trip lateness.
5. Train a simple gradient-boosted regressor; compare error across cities, service types and peak/off-peak periods.
6. Publish error bars and model documentation; suppress estimates when data is missing or stale.

### Responsible AI questions
- Could the system falsely portray some neighbourhoods/operators as perpetually unreliable because of poor telemetry?
- Are inferred train positions mistaken for verified GPS observations?
- Can users distinguish a statistical forecast from an official delay announcement?
- Are privacy-sensitive traces avoided and aggregate-only metrics retained?

## Further inspirational projects
- [SMOP](https://github.com/belgianmobility/nextmoov-smop-general) — multimodal Belgian open routing.
- [LOOM](https://github.com/ad-freiburg/loom) — automatically generated transit diagrams.
- [brussels_transit](https://github.com/bdamokos/brussels_transit) — modular public transport feeds.
- [GeoTransport](https://github.com/mm6683/GeoTransport) — Cloudflare Worker decoding GTFS-RT.
- [OVNu](https://github.com/bertt/OVNu) — build-time GTFS transformed into a static Netherlands website.
