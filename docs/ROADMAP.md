# Roadmap

## Phase 0 — Interactive design prototype ✅
- [x] Responsive map and visible demo watermark
- [x] Switch between Belgium, Netherlands and Spain
- [x] Filter by transport mode
- [x] Search demo routes and stations
- [x] Animated **simulated** markers, pause/play
- [x] Source studies, architecture and AI research concepts

## Phase 1 — Verified static network
- [ ] Pick one operator and obtain permitted GTFS Schedule
- [ ] Validate ZIP and service calendars, create geo-shapes from actual shape data
- [ ] Add geographic station search and accessible departure table
- [ ] Add proper attribution and licence summary per feed
- [ ] Add unit tests for midnight/DST and trip IDs

## Phase 2 — Live data (truthful by design)
- [ ] Secure server-side ingestion with cache, retries and validation
- [ ] Render observed vs inferred position types differently
- [ ] Expose update timestamps, stale feed warnings and trip provenance
- [ ] Add disruption and cancellation feeds
- [ ] Measure inference accuracy against independent GPS reference where possible

## Phase 3 — Intelligence
- [ ] Historical archive within data-licence restrictions
- [ ] Simple delay persistence baseline
- [ ] Calibrated ML forecast with interval estimates and evaluation
- [ ] Transfer risk and network accessibility experiments

## Phase 4 — Digital twin
- [ ] Timetable replay, what-if delays and scenario controls
- [ ] Open, reproducible evaluation notebooks
- [ ] Multi-country, cross-border trips and source-aware identity matching

### Non-goals
No scraping of restricted sites; no copying proprietary source code; no fabricated live location accuracy. The repository is independent and non-commercial unless stated otherwise.
