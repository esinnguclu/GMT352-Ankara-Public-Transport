
# Mini-world Definition

## 1. Description of the Mini-world

The mini-world represents the public transportation system and its spatial relationship with residential areas, pedestrian networks, and population distribution within the selected urban study area of Ankara, Türkiye.

The proposed system aims to support public transportation accessibility assessment and spatial decision-making in accordance with Sustainable Development Goal (SDG) Indicator 11.2.1.

## 2. Main Entities

The mini-world consists of six main entity sets:

- **Transport Stop:** Represents bus stops, metro stations, and other relevant public transportation access points.
- **Transport Route:** Represents public transportation routes operating within the study area.
- **Neighborhood:** Represents administrative neighborhood boundaries.
- **Residential Building:** Represents buildings used for residential purposes.
- **Pedestrian Segment:** Represents walkable road and pedestrian network segments.
- **Population Cell:** Represents spatial units containing aggregated population estimates.

Each entity has a unique identifier and relevant descriptive and spatial attributes.

## 3. Relationships and Business Rules

- A transport route can serve multiple transport stops.
- A transport stop can be served by multiple transport routes.
- A neighborhood may contain multiple transport stops.
- A neighborhood may contain multiple residential buildings.
- A residential building is assigned to one neighborhood based on its representative location.
- Population cells may spatially intersect one or more neighborhoods.
- Pedestrian segments form a connected or partially connected walking network.
- Residential buildings and population cells may have access to multiple transport stops.
- Some residential areas may not have convenient access to any transport stop.

Accessibility relationships are derived through spatial and network analysis rather than assumed to exist for every residential location.

## 4. Accessibility Criteria

The system adopts the following walking-distance thresholds based on the SDG 11.2.1 methodology:

- 500 meters for low-capacity public transportation.
- 1,000 meters for high-capacity public transportation.

Accessibility will be evaluated using the pedestrian network where suitable network data are available.

Overlapping accessibility areas will be combined to prevent double counting of the population.

## 5. Questions Supported by the Database

The database is designed to answer the following questions:

1. Which public transport stops are located within a selected neighborhood?
2. Which transportation routes serve a specific stop?
3. Which residential buildings have convenient access to public transportation?
4. Which neighborhoods have insufficient public transportation accessibility?
5. What proportion of the population has convenient access to public transportation?
6. Which areas should be prioritized for potential transportation improvements?

## 6. Scope and Limitations

The system focuses on spatial accessibility and transportation infrastructure management.

The following components are outside the current project scope:

- Real-time vehicle tracking.
- Ticketing and payment systems.
- Individual passenger travel records.
- Real-time traffic prediction.
- Mobile navigation applications.

The system uses aggregated population data rather than personal information.

The estimated accessibility indicator will depend on the completeness, accuracy, spatial resolution, and availability of the input datasets. It will not be presented as an official SDG statistic.

## 7. Expected Outcome

The mini-world provides the conceptual foundation for requirements analysis, Entity-Relationship modeling, UML diagrams, relational database implementation, and spatial accessibility queries.

The resulting system is intended to support evidence-based public transportation planning and the identification of potentially underserved urban areas.
