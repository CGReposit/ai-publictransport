# AI, Digital Governance & Public Transport

### Understanding the digital infrastructure of contemporary and future mobility

*Public administration · Artificial intelligence · Data governance · Intelligent transport systems*

---

This repository is a curated research overview of the digital transformation of public transport, situated within the broader study of **Public Administration, Artificial Intelligence and Governance**. It examines the technologies, data architectures and institutional arrangements that enable contemporary transport information services, and considers how AI may reshape mobility provision in the future.

Rather than proposing a new application, the collection uses existing European platforms as points of departure for understanding how transport networks become digitally observable, interoperable and intelligible to citizens.

> **Central question:** How do data infrastructures and algorithmic systems translate the complexity of public transport into accessible information, and what implications does this have for public governance, institutional accountability and the future of mobility?

## European examples

Three particularly compelling examples illustrate different dimensions of digital mobility. The order reflects their relevance as visual and technical references, not an empirical ranking of national transport systems.

| | Platform | Analytical focus |
|---|---|---|
| 🇧🇪 **Belgium** | [transitmap.be](https://transitmap.be/) | Spatial visualisation, vehicle-location inference, railway geometry and the integration of transport data into an intuitive representation of the physical network. |
| 🇳🇱 **Netherlands** | [OVatlas](https://ovatlas.nl/en/about/) | Nationwide multimodal integration, interoperability between operators, and the provision of timely passenger information. |
| 🇪🇸 **Spain** | [TrenTracker](https://trentracker.com/) | Railway monitoring, punctuality, disruptions, historical performance and the potential of predictive analysis. |

Read the [comparative case notes](docs/CASE_STUDIES.md) for a more detailed discussion, including what is publicly documented and what remains unknown.

## From physical infrastructure to digital legibility

A moving train on a map is the visible output of a much larger sociotechnical system. Timetables, operational updates, geographic datasets and shared identifiers must be aligned before a reliable representation is possible.

```mermaid
flowchart TD
    A["Physical transport network"] --> B["Operators & infrastructure managers"]
    B --> C["Timetables, vehicle observations, service updates"]
    C --> D["Data standards & access arrangements"]
    D --> E["Validation, integration & location inference"]
    E --> F["Maps, journey information & analytics"]
    E -.-> G["Potential AI prediction & decision support"]
    G -.-> F
    F --> H["Citizens, administrators & transport planners"]
    H -. feedback .-> B
```

The crucial distinction is between **observed**, **inferred** and **predicted** information. A vehicle marker may represent GPS telemetry or a position calculated from its timetable and last reported delay. Neither attractive visualisation nor real-time updates necessarily imply AI.

| Mechanism | Function | Governance significance |
|---|---|---|
| GTFS Schedule / GTFS Realtime | Standardised descriptions of services and operational updates | Common semantics and organisational interoperability |
| APIs and mobility data exchanges | Make information accessible across organisations | Access conditions, stewardship and dependence on providers |
| Geospatial processing and map matching | Connect reported events to physical routes | Accuracy, uncertainty and transparency |
| Web mapping and data visualisation | Render complex networks into interpretable interfaces | Citizen legibility, accessibility and trust |
| Statistical prediction and machine learning | Estimate future events when sufficiently validated | Accountability, evaluation, fairness and human oversight |

[Explore the underlying technical mechanisms →](docs/ARCHITECTURE.md)

## A digital governance perspective

These platforms are not merely technical artefacts. They illuminate questions at the intersection of public administration and digital infrastructure:

- **State and service legibility:** how the abstraction of physical mobility into data enables institutions and citizens to understand transport networks, while potentially obscuring what is not measured.
- **Interoperability and institutional capacity:** how common standards, sustainable data stewardship and cooperation across operators make integrated services possible.
- **Transparency and accountability:** how passengers distinguish factual observations from estimates, and who is responsible for misleading or erroneous information.
- **Public value and equity:** whether better information improves accessibility, service quality and inclusion across regions and social groups.
- **Digital sovereignty:** how dependence on vendors, proprietary data and platform intermediaries affects the ability of public authorities to govern essential infrastructure.

The EU's [multimodal travel information framework](https://transport.ec.europa.eu/transport-themes/smart-mobility/road/its-directive-and-action-plan/multimodal-travel-information_en) and the [Common European Mobility Data Space](https://transport.ec.europa.eu/transport-themes/smart-mobility/creating-common-european-mobility-data-space_en) are particularly relevant to examining these institutional foundations.

[Read the governance overview →](docs/GOVERNANCE.md)

## The future of AI in public transport

| Area of inquiry | Potential application | Public-administration question |
|---|---|---|
| Predictive mobility | Forecast delays and missed connections | How should uncertainty be communicated to passengers? |
| Intelligent network management | Detect disruptions and support service reallocation | Who retains operational responsibility? |
| Digital twins | Simulate alternative timetables, disruptions and investment scenarios | How can models inform policy without displacing democratic judgement? |
| Generative AI | Explain mobility information using attributable sources | How can reliability, multilingual access and correction be guaranteed? |
| Accessibility analytics | Identify transport deserts and barriers to essential services | Whose mobility is represented in the evidence? |
| Predictive infrastructure maintenance | Anticipate asset deterioration using sensor and historical data | What evidence and oversight are required before consequential decisions? |

[Explore future AI applications and limitations →](docs/AI_IDEAS.md)

These are research directions and possible applications, **not claims that the three reference platforms already use these AI techniques**.

## Research materials

| Reading | Coverage |
|---|---|
| [European case studies](docs/CASE_STUDIES.md) | Comparative notes on Belgium, the Netherlands and Spain |
| [Technical mechanisms](docs/ARCHITECTURE.md) | Data feeds, interoperability, APIs, interpolation, map rendering and provenance |
| [Mobility data sources](docs/DATA_SOURCES.md) | Standards, national and operator-level data infrastructure |
| [Digital and AI governance](docs/GOVERNANCE.md) | Institutional arrangements, public value, oversight and European policy |
| [Future AI applications](docs/AI_IDEAS.md) | Methods, conceivable uses, risks and evaluation |
| [Research questions](docs/RESEARCH_QUESTIONS.md) | Comparative inquiry and avenues for further reading |
| [Illustrative animation](examples/position-estimation.html) | Optional coding example using synthetic data, not a live service |

The case studies draw on public-facing information rather than an audit of proprietary code. Technical examples explain general mechanisms and do not claim to reproduce the internal architecture of any referenced platform. The collection is an independent learning resource, not an official transport service or software deployment.

---

*Curated by [CGReposit](https://github.com/CGReposit) as an exploration of digital government, artificial intelligence and the future of public mobility.*
