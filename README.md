# 🚆 AI Public Transport Lab

### Europe in motion — open mobility, interactive maps and AI research

[![Explore demo](https://img.shields.io/badge/Explore-interactive%20demo-17a998)](https://cgreposit.github.io/ai-publictransport/) [![Status](https://img.shields.io/badge/Status-experimental-4b647e)](#project-status) [![Map](https://img.shields.io/badge/Map-MapLibre-6677db)](https://maplibre.org/)

**AI Public Transport Lab** is an independent, experimental project exploring how public transport data, interactive cartography and artificial intelligence can make Europe's transport networks more understandable. It begins with **Belgium, the Netherlands and Spain** and seeks to develop transparent, technically reproducible public-transit visualisations.

**[→ Explore the prototype](https://cgreposit.github.io/ai-publictransport/)** (GitHub Pages must be enabled in repository settings). The current map is a **fictional, illustrative simulation**, not live or operational data.

## Inspiration: three exceptional examples

| Country | Website | What makes it remarkable | Technical lessons |
|---|---|---|---|
| 🇧🇪 Belgium | **[transitmap.be](https://transitmap.be/)** · [About](https://transitmap.be/about) | 3D terrain and buildings, moving trains, buses and trams, vehicle-following, rich information | Estimated positions along track geometry, schedule/real-time fusion, visual feedback |
| 🇳🇱 Netherlands | **[OVatlas](https://ovatlas.nl/en/about/)** | Near-live vehicle markers, multiple operators, route and departure information, sharing | Integration of NDOV loket and OVapi feeds, friendly search/filter UX |
| 🇪🇸 Spain | **[TrenTracker](https://trentracker.com/)** · [Methodology](https://trentracker.com/acerca) · [Data](https://trentracker.com/datos) | Train locations, incidents, delay analysis and historical service quality | Train tracking when direct GPS is absent, uncertainty, route analytics and data archives |

**Attribution and independence:** these projects are inspirations, not partners or sources of copied code. Their public documentation describes some mechanisms; their full proprietary internal architecture has not been verified. This repository implements its own demonstration.

## Features available now

- 🗺️ **Interactive dark map** powered by MapLibre GL JS and public vector basemap resources.
- 🇧🇪 🇳🇱 🇪🇸 **Three geographic views** — Belgium, the Netherlands and Spain.
- 🚆 🚊 🚇 **Illustrative routes and animated vehicles**, with country and transport-mode filters.
- 🔎 **Route and city search**; click a route to zoom into its approximate route.
- ⏯️ **Pause/resume demonstration animation** and reset the view.
- 📖 **Data provenance, system architecture, AI research ideas and phased roadmap.**
- 🧪 **Clearly labelled simulation**: every route/vehicle is an example, not a live feed.

## How these systems work

```mermaid
flowchart LR
  A[Scheduled GTFS] --> D[Normalized stops and trips]
  B[GTFS-RT / operator API] --> E[Observed positions and delay updates]
  C[Rail geometry / GTFS shapes] --> F[Geospatial network]
  D --> G[Trip matching and location inference]
  E --> G
  F --> G
  G --> H[Positions with provenance and timestamps]
  H --> I[Map and journey experience]
  H --> J[Optional AI prediction / analytics]
  J --> I
```

**Important distinction:** train markers may reflect actual GPS, provider-derived positions, or estimated travel between stops based on timetables and delay reports. Smooth visual movement does not guarantee precise location. Each data point should state its source, freshness and whether it is measured or estimated.

For details, see **[technical architecture](docs/ARCHITECTURE.md)** and the **[data-source catalogue](docs/DATA_SOURCES.md)**.

## Artificial intelligence ideas

| Experiment | Key question | Method to explore |
|---|---|---|
| **Delay prediction** | How late will a train arrive? | Time-series features and gradient-boosted models |
| **Transfer risk** | Will a passenger make their connection? | Probabilistic predictions using delay distributions |
| **Disruption detection** | Is something abnormal happening along a corridor? | Headway analysis and change-point detection |
| **Natural-language transport assistant** | Can people ask complex questions about their network? | Grounded queries over official timetable and incident records |
| **Digital twins** | How would networks respond to hypothetical changes? | Historical playback and simulation |
| **Accessibility intelligence** | Which districts experience poor access? | Multimodal travel-time and spatial equity analysis |

Explore **[all AI project ideas](docs/AI_IDEAS.md)** and the **[development roadmap](docs/ROADMAP.md)**.

## Repository layout

```text
ai-publictransport/
├── index.html                 # Interactive MapLibre demonstration
├── data/
│   └── demo-network.json     # Illustrative routes and fictional vehicle counts
├── docs/
│   ├── ARCHITECTURE.md       # GTFS, GTFS-RT, estimation, API and provenance
│   ├── DATA_SOURCES.md      # Belgium, NL, Spain, standards, permissions
│   ├── AI_IDEAS.md           # Testable ML proposals, metrics and safeguards
│   └── ROADMAP.md            # Implementation phases
├── .gitignore
└── README.md
```

## Getting started

```bash
git clone https://github.com/CGReposit/ai-publictransport.git
cd ai-publictransport
python3 -m http.server 8000
# Open http://localhost:8000
```

The prototype depends on externally hosted MapLibre scripts and map tiles. It requires internet access but **no API keys**. To publish on GitHub Pages: open **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save.

## Suggested technology stack for a real deployment

| Layer | Recommended technology |
|---|---|
| Frontend | MapLibre GL JS, responsive HTML/CSS/JavaScript (later React/TypeScript if needed) |
| Basemap | OpenStreetMap-compatible licensed vector tiles |
| Network data | GTFS Schedule, GTFS-Realtime, operator APIs, permitted rail geometry |
| ETL and APIs | Python, FastAPI or edge worker, with caching |
| Storage | SQLite/Parquet for exploration; PostGIS for a scaled deployment |
| Analytics | Pandas, scikit-learn and gradient-boosted models |
| Hosting | GitHub Pages for static UI; external worker/service for live feeds |

This is a **proposed design**, not a claim about the precise stack used by transitmap.be, OVatlas or TrenTracker.

## Other open-source projects worth exploring

- [Belgian Mobility SMOP](https://github.com/belgianmobility/nextmoov-smop-general) — interoperable Belgian public-transport route planning.
- [brussels_transit](https://github.com/bdamokos/brussels_transit) — modular GTFS/realtime transit dashboard.
- [GeoTransport](https://github.com/mm6683/GeoTransport) — De Lijn tracking using Cloudflare Workers.
- [OVNu](https://github.com/bertt/OVNu) — a Netherlands GTFS-driven static website.
- [LOOM](https://github.com/ad-freiburg/loom) — geographic and schematic transit map generation.

## Project status

| Capability | State |
|---|---|
| Interactive map and filters | ✅ Prototype committed |
| Demonstration route animations | ✅ Fictional / illustrative |
| Live vehicle positions | 🔜 Not connected |
| Validated official network geometry | 🔜 Not connected |
| Delay forecasting with measured accuracy | 🔬 Future research |
| Train tracking digital twin | 🔬 Future research |

**Data integrity and licensing:** The demonstration is not intended for journey planning. No live GPS or operator feed is currently used. Production use requires validating providers' access conditions, attribution, allowed reuse, rate limits and data-retention policies.

---

**Independent project by [CGReposit](https://github.com/CGReposit)** · Exploring intelligent transport infrastructure, open mobility and digital cartography.
