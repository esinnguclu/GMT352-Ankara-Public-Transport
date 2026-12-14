
# Mini-world Definition

## 1. Description of the Mini-world

The mini-world represents the public transportation
system and its spatial relationships with residential
areas, pedestrian networks, administrative boundaries,
and population distribution within the selected
urban study area of Ankara, Türkiye.

The proposed GIS-Based Public Transportation
Accessibility and Management System aims to
integrate transportation infrastructure management,
spatial accessibility analysis, and decision support
in accordance with Sustainable Development Goal
(SDG) Indicator 11.2.1.

The system provides a spatial database framework
for managing transportation infrastructure,
evaluating pedestrian accessibility, estimating
population coverage, and identifying potentially
underserved residential areas.

The proposed system integrates PostgreSQL/PostGIS
for spatial database management and QGIS for
spatial visualization and analytical workflows.

## 2. Entity Sets

The final mini-world consists of eight strong
entity sets and one dependent weak entity set.

| Entity | Entity Type | Description | Geometry |
|---|---|---|---|
| Transport Stop | Strong | Bus stops, metro stations, and other public transport access points | Point |
| Transport Route | Strong | Public transportation routes operating within the study area | MultiLineString |
| Neighborhood | Strong | Administrative neighborhood boundaries | MultiPolygon |
| Residential Building | Strong | Buildings used for residential purposes | MultiPolygon |
| Pedestrian Segment | Strong | Road and pedestrian network segments used in walking analysis | LineString |
| Population Cell | Strong | Spatial units containing aggregated population estimates | Polygon |
| Pedestrian Node | Strong | Connection points of the pedestrian network | Point |
| Accessibility Assessment | Strong | Recorded neighborhood-level accessibility analysis results | Non-spatial |
| Route Stop | Weak | Ordered occurrences of transport stops within transport routes | Non-spatial |

Each strong entity has a unique identifier
and relevant descriptive attributes.

Spatial entities also contain geometry attributes.

The Route Stop weak entity is identified through
its associated transport route and its sequence
position within that route.

The conceptual model therefore contains nine
entity sets, including seven spatial entities
and two non-spatial entities.

## 3. Relationships and Business Rules

### 3.1. Transportation Infrastructure

A transport route may serve multiple transport
stops, and a transport stop may be served by
multiple transport routes.

This many-to-many association is represented
through the Route Stop weak entity.

The following structural rules apply:

- A transport route may contain zero or multiple
  ordered Route Stop occurrences.
- Each Route Stop occurrence belongs to exactly
  one transport route.
- Each Route Stop occurrence references exactly
  one transport stop.
- A transport stop may be referenced by zero
  or multiple Route Stop occurrences.
- Each stop sequence position must be unique
  within its associated transport route.
- The same physical transport stop may occur
  more than once within a route at different
  sequence positions.

Each transport route record represents a
specific ordered route direction or service
pattern.

The Route Stop entity preserves the order
of transport stops and supports route-based
database queries.

### 3.2. Administrative and Residential Structure

The administrative structure provides the
spatial framework for neighborhood-level
transportation accessibility assessment.

The following rules apply:

- A neighborhood may contain zero or multiple
  transport stops.
- Each transport stop is assigned to exactly
  one neighborhood within the study area.
- A neighborhood may contain zero or multiple
  residential buildings.
- Each residential building is assigned to
  exactly one neighborhood based on its
  representative location.
- Population cells may spatially intersect
  multiple neighborhoods.
- Neighborhoods may spatially intersect
  multiple population cells.

Population allocation across neighborhood
boundaries shall follow a documented and
consistent spatial allocation method.

Only intersections with positive overlapping
area shall contribute to area-based population
allocation.

### 3.3. Pedestrian Network

The pedestrian network represents the spatial
connectivity required for walking-distance
calculations.

The network consists of pedestrian nodes
and pedestrian segments.

The following rules apply:

- Each pedestrian segment has exactly one
  starting node and one ending node.
- A pedestrian node may be connected to
  zero or multiple pedestrian segments.
- Pedestrian segment lengths provide
  distance-based walking costs.
- Segment geometries must correspond to
  their associated network node locations.
- Transport stops, residential locations,
  and population representative points
  may be connected to the pedestrian
  network for accessibility analysis.

The start and end roles of pedestrian segments
define network topology and do not necessarily
indicate one-way pedestrian movement.

Spatial connections between transportation
stops, residential locations, population
representative points, and pedestrian network
components shall be established during
accessibility analysis using a documented
spatial matching procedure.

These analytical connections do not require
additional permanent relational tables.

### 3.4. Accessibility Assessment

Accessibility assessments represent the
results of spatial and network-based analysis
performed for individual neighborhoods.

The following rules apply:

- A neighborhood may have zero or multiple
  accessibility assessments.
- Each accessibility assessment belongs to
  exactly one neighborhood.
- Each assessment records its date, scenario,
  analysis method, walking-distance thresholds,
  estimated accessible population, and
  estimated total population.
- Accessibility percentages are calculated
  from population estimates.
- Accessible population shall not exceed
  total population.
- Population estimates shall not be negative.
- Overlapping accessibility areas shall
  not result in population double counting.

Multiple assessments support comparisons
between neighborhoods, analysis dates,
methodologies, and transportation scenarios.

Accessibility relationships between residential
locations and transport stops are derived
through spatial and pedestrian network analysis.

## 4. Conceptual Relationship Summary

The final conceptual ER model contains eight
relationship sets.

| ID | Relationship | Participating Entities | Cardinality |
|---|---|---|---|
| R01 | Has_Occurrence | Transport Route – Route Stop | 1:N |
| R02 | References | Transport Stop – Route Stop | 1:N |
| R03 | Contains_Stop | Neighborhood – Transport Stop | 1:N |
| R04 | Contains_Building | Neighborhood – Residential Building | 1:N |
| R05 | Intersects | Neighborhood – Population Cell | M:N |
| R06 | Starts_At | Pedestrian Segment – Pedestrian Node | N:1 |
| R07 | Ends_At | Pedestrian Segment – Pedestrian Node | N:1 |
| R08 | Has_Assessment | Neighborhood – Accessibility Assessment | 1:N |

Has_Occurrence is the identifying relationship
between the Transport Route strong entity
and the Route Stop weak entity.

The Intersects relationship is derived from
spatial geometries using PostGIS operations
and does not require an additional permanent
relational table.

Detailed cardinality ratios and participation
constraints are documented separately in
the Cardinality and Participation Constraints
document.

## 5. Accessibility Criteria

### 5.1. Walking-distance Thresholds

The system adopts the following default
walking-distance thresholds based on the
SDG 11.2.1 methodology:

| Transportation Category | Walking-distance Threshold |
|---|---:|
| Low-capacity public transportation | 500 meters |
| High-capacity public transportation | 1000 meters |

Low-capacity transportation may include
bus and tram services.

High-capacity transportation may include
metro and railway services.

The final transportation classification
shall follow the adopted methodology and
available transportation datasets.

Alternative walking-distance thresholds
may be evaluated through documented
scenario analyses.

### 5.2. Network-based Accessibility

Walking distances shall be calculated using
the pedestrian network where suitable
network data are available.

Network-based analysis considers pedestrian
connectivity rather than relying exclusively
on straight-line distances.

Any simplified distance-based approximation
shall be explicitly documented.

Overlapping accessibility areas shall be
combined before population estimation to
prevent double counting.

### 5.3. Population Accessibility Estimation

The estimated accessibility percentage
is calculated as:

Accessibility (%) = (Accessible Population / Total Population) × 100

Where:

- Accessible Population represents the
  estimated population with convenient
  access to public transportation.
- Total Population represents the estimated
  population within the corresponding
  neighborhood or study area.

If the total population equals zero,
the accessibility percentage is undefined.

The calculated percentage represents a
spatial estimate related to SDG Indicator
11.2.1 rather than an official indicator value.

## 6. System Actors and Stakeholders

The system is designed to support four
primary system actors.

| Actor | Main Responsibility |
|---|---|
| Database Administrator | Database management, data integrity, and user access control |
| GIS Analyst | Spatial data processing, network analysis, accessibility estimation, and map generation |
| Transportation Planner | Interpretation of accessibility results and evaluation of potential transportation improvements |
| Authorized Viewer | Authorized viewing of transportation information, maps, and assessment results |

Additional stakeholders may include municipal
authorities, public transportation operators,
urban planning organizations, researchers,
and residents.

Stakeholders represent individuals or
organizations affected by the system or
its analytical outcomes.

Not all stakeholders directly interact
with the proposed software system.

Detailed actor responsibilities and access
permissions are documented in the Actors
and Stakeholders document.

## 7. Questions Supported by the Database

The database is designed to answer the
following questions:

| ID | Database Question |
|---|---|
| Q01 | Which public transport stops are located within a selected neighborhood? |
| Q02 | Which transportation routes serve a particular transport stop? |
| Q03 | What is the ordered sequence of stops along a transport route? |
| Q04 | Which residential buildings have convenient access to public transportation? |
| Q05 | Which pedestrian network segments connect residential areas to transport stops? |
| Q06 | Which neighborhoods have insufficient public transportation accessibility? |
| Q07 | What proportion of the population has convenient access to public transportation? |
| Q08 | How do accessibility results vary between neighborhoods? |
| Q09 | How do accessibility results change under different analysis scenarios? |
| Q10 | Which areas should be investigated for potential transportation improvements? |

These questions establish the basis for
relational queries, spatial queries,
network analysis, and accessibility
assessment workflows.

At least five SQL queries shall be
implemented and demonstrated during
the database implementation stage.

## 8. Logical Relational Structure

The eight strong entity sets and one weak
entity set are represented through nine
relational database tables.

| ID | Relational Table | Primary Key | Spatial |
|---|---|---|---|
| T01 | Transport_Stop | stop_id | Yes |
| T02 | Transport_Route | route_id | Yes |
| T03 | Neighborhood | neighborhood_id | Yes |
| T04 | Residential_Building | building_id | Yes |
| T05 | Pedestrian_Segment | segment_id | Yes |
| T06 | Population_Cell | cell_id | Yes |
| T07 | Pedestrian_Node | node_id | Yes |
| T08 | Accessibility_Assessment | assessment_id | No |
| T09 | Route_Stop | (route_id, stop_sequence) | No |

The Route_Stop table implements the weak
entity and preserves the ordered association
between transport routes and transport stops.

Primary keys, foreign keys, domain constraints,
spatial geometry types, and integrity rules
are documented in the Relational Schema.

Spatial relationships that can be derived
from geometry shall be evaluated using
PostGIS spatial operations where appropriate.

The AccessibilityService class defined in
the UML Class Diagram represents analytical
software functionality and does not introduce
an additional relational database table.

## 9. Spatial Data and Implementation Strategy

### 9.1. Spatial Reference System

The preliminary projected coordinate
reference system is:

WGS 84 / UTM Zone 36N — EPSG:32636.

The final selection shall be confirmed
after the study area and input datasets
are finalized.

All spatial datasets shall be transformed
into a consistent coordinate reference
system before metric distance and area
calculations.

### 9.2. Potential Data Sources

The following data categories and potential
sources are considered for implementation.

| Data Category | Potential Source |
|---|---|
| Public transportation stops | OpenStreetMap or available official transportation datasets |
| Public transportation routes | OpenStreetMap or available official route datasets |
| Neighborhood boundaries | Available administrative boundary datasets |
| Residential buildings | OpenStreetMap or other available building footprint datasets |
| Pedestrian network | OpenStreetMap road and pedestrian network data |
| Population distribution | Available gridded population datasets |
| Accessibility assessments | Results generated by the proposed analytical workflow |

The final datasets shall be selected
according to availability, completeness,
spatial coverage, licensing conditions,
and project feasibility.

The listed sources are potential inputs
and do not indicate that data acquisition
or integration has already been completed.

### 9.3. Synthetic and Real-world Data

Artificial records shall be generated to
test database structure, referential
integrity, and query functionality.

The planned minimum number of synthetic
records is presented below.

| Component | Planned Quantity |
|---|---:|
| Relational tables | 9 |
| Minimum artificial records per table | 200 |
| Minimum total artificial records | 1800 |

All nine relational tables shall contain
data provenance attributes identifying
synthetic records and original data sources.

Synthetic data shall not be presented
as evidence of actual transportation
conditions in Ankara.

Real-world datasets shall be integrated
separately during the database
implementation stage.

## 10. Conceptual and UML System Design

The mini-world provides the foundation
for the conceptual ER model and three
complementary UML diagrams.

### 10.1. Entity-Relationship Model

![Conceptual ER Diagram](Diagrams/ER_Diagram.png)

**Figure 1.** Conceptual Entity-Relationship
model representing nine entity sets, eight
relationships, cardinality ratios, and
participation constraints.

### 10.2. UML Use-case Model

![UML Use-case Diagram](Diagrams/Use_Case_Diagram.png)

**Figure 2.** UML use-case diagram representing
system actors, functional interactions,
and accessibility-related operations.

### 10.3. UML Class Model

![UML Class Diagram](Diagrams/Class_Diagram.png)

**Figure 3.** UML class diagram representing
data classes, structural associations,
multiplicities, and analytical service
functionality.

### 10.4. UML Sequence Model

![UML Sequence Diagram](Diagrams/Sequence_Diagram.png)

**Figure 4.** UML sequence diagram illustrating
the accessibility assessment workflow,
system interactions, and alternative
validation scenarios.

Together, these models describe the
structural, functional, static, and
dynamic aspects of the proposed system.

## 11. Scope and Limitations

### 11.1. Project Scope

The system focuses on:

- Spatial public transportation accessibility.
- Transportation infrastructure management.
- Pedestrian network analysis.
- Population accessibility estimation.
- Neighborhood-level accessibility assessment.
- Spatial visualization.
- Academic decision support.

### 11.2. Out-of-scope Components

The following components are outside
the current project scope:

- Real-time vehicle tracking.
- Ticketing and payment systems.
- Individual passenger travel records.
- Real-time traffic prediction.
- Mobile navigation applications.
- Individual mobility profiling.
- Real-time transportation scheduling.

### 11.3. Methodological Limitations

Accessibility estimates depend on the
availability, completeness, and accuracy
of transportation infrastructure,
pedestrian network, residential building,
and population datasets.

The proposed system does not fully
represent all dimensions of public
transportation accessibility, including
service frequency, affordability,
individual mobility limitations,
and temporal variations.

The final study area and dataset selection
will depend on data availability and
project feasibility.

The system uses aggregated population
data rather than personal information.

Artificial records generated for database
testing will be clearly distinguished
from real-world datasets.

The estimated accessibility indicator
will not be presented as an official
SDG statistic.

The analytical results are intended
for academic investigation and spatial
decision support.

## 12. Final Design Summary

| Design Component | Quantity |
|---|---:|
| Strong entities | 8 |
| Weak entities | 1 |
| Total conceptual entities | 9 |
| Conceptual relationships | 8 |
| Identifying relationships | 1 |
| Spatial entities | 7 |
| Non-spatial entities | 2 |
| Proposed relational tables | 9 |
| System actors | 4 |
| UML diagrams | 3 |
| UML use cases | 15 |
| UML classes | 10 |
| Sequence diagram participants | 5 |
| Supported database questions | 10 |
| Minimum planned synthetic records | 1800 |

The conceptual and logical design components
provide the foundation for the subsequent
physical database implementation.

Database population, real-world data
integration, SQL query execution, and
analytical validation are planned for
the following implementation stage.

## 13. Expected Outcome

The mini-world establishes a consistent
conceptual foundation for requirements
analysis, Entity-Relationship modeling,
UML diagrams, relational database
implementation, and spatial accessibility
queries.

The proposed system is intended to support
sustainable and inclusive transportation
planning, identify potentially underserved
residential areas, and provide a reproducible
framework for public transportation
accessibility assessment.

The integration of spatial database
management and pedestrian network analysis
provides a structured approach to examining
the relationship between transportation
infrastructure, residential distribution,
and population accessibility in Ankara.

The final system is expected to demonstrate
the applicability of geospatial database
technologies to sustainable urban
transportation challenges.

## 14. Related Project Documents

- [Actors and Stakeholders](Actors_and_Stakeholders.md)
- [Requirements II](Requirements_II.md)
- [Entities and Attributes](Entities_and_Attributes.md)
- [Cardinality and Participation Constraints](Cardinality_and_Participation.md)
- [Relational Schema](Relational_Schema.md)
- [System Design Diagrams](Diagrams/README.md)
