# Public transport data sources and permissions

These are **research entry points** as of January 2027, not a guarantee of open, anonymous, unrestricted API access. Verify current provider contracts, licences, redistribution terms and API limits before deployment.

| Region | Source | Data / relevant standards | Notes |
|---|---|---|---|
| Belgium | [Belgian Mobility](https://data.belgianmobility.io/) | Operator GTFS Schedule / GTFS-RT | SNCB and other operators; access and attribution requirements vary |
| Belgium | [transportdata.be](https://transportdata.be/dataset/) | National catalogue, GTFS, NeTEx | Index of datasets; check source-specific licenses |
| Belgium | [Infrabel Open Data](https://opendata.infrabel.be/) | Rail topology, points and route geometry | Useful for track-following estimates; verify geometry version |
| Belgium | [iRail API](https://docs.irail.be/) | Station departures, train-related information | Supports passenger-facing services; observe its terms |
| Belgium | [MobilityTwin.Brussels](https://mobilitytwin.brussels/) | Live and historical transport APIs | Research-scale API and documented endpoints |
| Netherlands | [NDOV loket](https://ndovloket.nl/) | National public transport datasets | Access and authentication rules must be verified |
| Netherlands | [OVapi](https://www.ovapi.nl/) | GTFS and near-real-time transit | Dutch consolidated feeds vary by mode/provider |
| Netherlands | [OVNu (open source)](https://github.com/bertt/OVNu) | Static GTFS with generated JSON + Leaflet | Excellent static-site learning reference |
| Spain | [Renfe Open Data](https://data.renfe.com/) | Schedules and real-time publications | Not all train classes provide GPS |
| Spain | [TrenTracker datasets](https://trentracker.com/datos) | Aggregated delays, incidents, cancellations | Third-party derived exports, subject to site restrictions |
| Europe | [Mobility Database](https://mobilitydatabase.org/) | Index of GTFS/GTFS-RT feeds | Discovery catalogue, not a blanket licensing grant |
| Mapping | [OpenStreetMap](https://www.openstreetmap.org/copyright) | Roads/rail geography | ODbL attribution and obligations |
| Mapping | [MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/) | WebGL map renderer | Renderer only; bring your own permitted basemap tiles |

### Caveats
- **Real-time** does not necessarily mean **raw GPS**. Operator ETA feeds can be used to calculate *inferred* locations.
- Attribution/licensing applies to data **and** tile providers, separately.
- A public webpage is not necessarily a public API, and third-party websites should not be scraped against their terms.
- Validate source update cadence, timezone, trip identity and station identifiers rather than assuming national uniformity.
