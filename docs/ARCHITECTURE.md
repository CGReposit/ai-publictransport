# Technical mechanisms: from transit feeds to moving maps

This note explains common architectural patterns underpinning modern transit information services. It is an educational overview, not a specification for a new application or a verified reconstruction of the reference platforms.

## 1. Data standards
**GTFS Schedule** is typically a ZIP of CSV tables: `agency.txt`, `routes.txt`, `trips.txt`, `stop_times.txt`, `stops.txt`, `calendar.txt` / `calendar_dates.txt`, and optional `shapes.txt`, `frequencies.txt` and transfers. Join trips to routes, stop_times, shape_id and service calendars. Remember that GTFS times can exceed 24:00:00 for after-midnight services.

**GTFS Realtime** is protobuf with three independent feed types: VehiclePositions, TripUpdates and Alerts. A feed may omit vehicle coordinates entirely. Not all feeds are public or subject to identical access rules. Preserve entity timestamps, IDs and incrementality semantics.

## 2. Integration pipeline
```mermaid
flowchart TD
  S[Static GTFS / NeTEx] --> N[Normalize agency/route/trip/stops]
  R[GTFS Realtime / operator updates] --> V[Validate & timestamp observations]
  G[Track geometry / GTFS shapes] --> M[Graph & polyline index]
  N --> J[Trip identity matching]
  V --> J
  J --> P{Raw coordinates available?}
  P -->|Yes| Q[Snap cautiously to permitted geometry]
  P -->|No| T[Infer progress from stop timing]
  M --> Q
  M --> T
  Q --> O[GeoJSON position + metadata]
  T --> O
  O --> A[Cache API / streaming snapshots]
  A --> U[Map UI with evidence labels]
```
For maintainability, isolate each operator feed behind an adapter with a common return schema. Poll providers in accordance with their published limits, apply backoff, normalize identifiers and cache results on the backend. Do not ship provider API keys to browsers. Cache stale data with explicit age, or omit it, rather than silently presenting it as fresh.

## 3. Estimating a position when GPS is unavailable
Given a trip's ordered stops A and B, estimated departure `tA`, arrival `tB`, and current time `t`:
```
fraction = clamp((t - tA) / (tB - tA), 0, 1)
distance = fraction * total_segment_length
position = pointAlongPolyline(segment_shape, distance)
```
This **illustrative** constant-speed baseline is convenient but cannot represent acceleration, stops at signals, diversion or track occupancy. For better accuracy, use prior observations, observed running times and segment-specific speed models. Never interpolate in straight lat/lon coordinates when the actual route is curved: use cumulative distance along route geometry. Choose an appropriate projection for distance calculations.

**Time and DST:** timestamps should be timezone-aware; GTFS local service days differ from calendar days and may cross midnight. Avoid dividing by zero and define how missing/cancelled trips are handled.

## 4. Honest provenance & uncertainty
Each rendered object should include:
```json
{
  "trip_id": "example-trip",
  "coordinates": [4.4025, 51.2194],
  "position_type": "schedule_estimate",
  "observed_at": null,
  "generated_at": "2027-01-01T12:00:00Z",
  "source": "illustrative_example",
  "confidence": null,
  "age_seconds": null
}
```
Recommended `position_type` enums: `gps_observed`, `provider_estimate`, `schedule_estimate`, `demo_simulated`. Keep source, freshness, and uncertainty explicit; never invent confidence numbers without empirical calibration. Visually differentiate markers, with a legend and accessible text.

## 5. Common architectural layers
- **Ingestion**: Python scheduled workers or Cloudflare Worker; provider-specific authentication held in secrets.
- **Storage**: SQLite/Parquet for prototypes; PostgreSQL/PostGIS for historical or large-scale analysis.
- **API**: FastAPI with `/vehicles`, `/routes`, `/stops`, `/alerts` and metadata timestamps; rate limits and cache headers.
- **Frontend**: MapLibre GL JS for large vector maps and optional pitch/3D, GeoJSON layers, clustering and line layers; semantic panels/search and accessibility.
- **AI**: separate inference service for delay/disruption/connection predictions with confidence intervals and model version.
- **Hosting**: GitHub Pages for *static* frontend only; live aggregation needs an external backend or pre-generated public snapshots within provider terms.

## 6. Data contracts and accountability
Return only provider-permitted fields, an explicit observation source, timestamp, geometry identity, and service-day context. Distinguish cancelled service from stale/missing telemetry. Disable features when live input fails. Have tests for GTFS shape ordering, night trips, DST switches, missing stop IDs, duplicated trip IDs, feed staleness and protobuf decoding.

## 7. What the inspiration sites actually disclose
- **transitmap.be/about**: Belgian Mobility schedules and updates; Infrabel rail network; some NMBS train positions estimated, 3D render and iRail carriage composition; aerial imagery and MapLibre-style concepts cannot be assumed as exact internals without source audit.
- **ovatlas.nl/en/about**: NDOV loket and OVapi live feeds, disruption data and refreshed vehicle tracking. It does **not** publish a full architecture on that page.
- **trentracker.com/acerca** and **/datos**: describes interpolation for certain trains, data-source distinctions, disruption/late-arrival analysis and downloadable historical aggregates. Internal source implementation is not independently verified.

## 8. Analytical implications
A useful empirical inquiry would examine one permitted operator feed, trace its data from source to visualisation, and evaluate inferred positions against independent observations. This would establish both technical accuracy and the limits of digital legibility. An open standard improves interoperability, but it does not guarantee complete or equally accurate records.

## Further reading
- [GTFS standards overview](https://gtfs.org/getting-started/what-is-gtfs/)
- [MapLibre GL JS documentation](https://maplibre.org/maplibre-gl-js/docs/)
- [Digital governance](GOVERNANCE.md)
