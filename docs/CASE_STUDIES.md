# Comparative overview: European transport information platforms

These three cases are selected for their different contributions to understanding digital mobility. They are illustrative rather than representative of all public transport systems, and this is not a comparative performance assessment.

## Belgium — [transitmap.be](https://transitmap.be/)

**Focus: visualising the network as a physical system.**

The Belgian example is especially compelling because the interface places moving transport services within a geographic environment instead of treating the railway as an abstract diagram. Public explanations describe the use of timetable/service data and railway geometry to estimate the positions of some trains. See the site's own [about information](https://transitmap.be/about) for the applicable methodology.

Mechanisms worth examining:
- Aligning route shapes with scheduled stops and service updates.
- Estimating progress along a route in the absence of exact vehicle telemetry.
- Rendering large numbers of geospatial features with interactive camera movement.
- Combining data from different organisations, including transport operators and infrastructure managers.

Governance significance: digital legibility depends on what providers make observable. An estimated train location is not equivalent to an observed location; users need to understand that distinction.

## Netherlands — [OVatlas](https://ovatlas.nl/en/about/)

**Focus: interoperability and integrated passenger information.**

OVatlas is an example of a nationwide multimodal interface, drawing attention to how train, bus, tram and metro information can be made meaningful within the same visual environment. Its about page is the primary reference for its stated sources and functionality.

Mechanisms worth examining:
- Common identifiers for operators, routes, stops and trips.
- Integration of timetable information and dynamic updates from different modes.
- Normalisation of update cadence, service calendars and location formats.
- User-facing search and presentation of journey information.

Governance significance: common standards and institutional cooperation can make fragmented service provision appear coherent to passengers. This should not be confused with institutional consolidation or universal data completeness.

## Spain — [TrenTracker](https://trentracker.com/)

**Focus: railway performance, monitoring and temporal analytics.**

The Spanish example is particularly relevant to examining the relationship between real-time information, disruption analysis and historical service performance. Its own [methodology](https://trentracker.com/acerca) and [data pages](https://trentracker.com/datos) are useful starting points for examining definitions and coverage.

Mechanisms worth examining:
- Linking train identifiers, service schedules and operational updates.
- Estimating movement where direct position observations are missing.
- Aggregating delays and disruption events into historical performance measures.
- Establishing suitable labels and baselines for subsequent prediction.

Governance significance: independent monitoring may improve transparency, but delay metrics depend on data coverage, cancellations, definitions and treatment of missing records.

## Comparative analytical matrix

| Dimension | Belgian reference | Dutch reference | Spanish reference |
|---|---|---|---|
| Main analytical emphasis | Spatial legibility | Multimodal interoperability | Performance visibility |
| Coding mechanisms to investigate | Route interpolation, rendering | Feed ingestion, identifier matching | Time-series aggregation, event analysis |
| Governance lens | Transparency of inferred positions | Coordination and shared standards | Accountability through performance evidence |
| Possible future AI direction | Calibrated location estimates | Connection-risk forecasting | Arrival-delay prediction |

The final row is **prospective**, not evidence of existing machine learning in these websites. No complete source-code audit, independent accuracy measurement or quantitative national comparison has been conducted.
