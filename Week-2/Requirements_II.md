
# Requirements – II

## 1. Introduction

This document extends the preliminary requirements
defined in Week 1 and provides detailed specifications
for the conceptual and logical design of the GIS-Based
Public Transportation Accessibility and Management
System in Ankara, Türkiye.

The requirements are based on the defined mini-world,
system actors, stakeholder needs, and SDG Indicator
11.2.1.

The final system design consists of nine conceptual
entities, eight relationships, nine relational
database tables, and three UML diagrams.

The proposed system integrates spatial database
management, pedestrian network analysis, population
accessibility estimation, and spatial decision support.

## 2. Detailed Functional Requirements

| ID | Requirement | Description | Priority |
|---|---|---|---|
| FR01 | Transport Stop Management | Add, update, delete, and retrieve public transport stop records. | Mandatory |
| FR02 | Transport Route Management | Manage transport routes and their ordered Route Stop occurrences. | Mandatory |
| FR03 | Spatial Data Management | Import, store, validate, and manage spatial and non-spatial datasets. | Mandatory |
| FR04 | Transport Stop Search | Retrieve transport stops according to location, neighborhood, and transportation type. | Mandatory |
| FR05 | Accessibility Analysis | Calculate walking distances between residential locations and public transport stops using the pedestrian network. | Mandatory |
| FR06 | Underserved Area Identification | Identify residential areas and neighborhoods with insufficient public transport accessibility. | Mandatory |
| FR07 | SDG Indicator Estimation | Estimate the proportion of the population with convenient access to public transportation. | Mandatory |
| FR08 | Spatial Visualization | Generate and display transportation infrastructure, population distribution, and accessibility maps in QGIS. | Mandatory |
| FR09 | Scenario Evaluation | Evaluate potential improvements associated with proposed transport stops. | Optional |
| FR10 | Pedestrian Network Management | Maintain pedestrian nodes, segments, connectivity, and walking-distance costs. | Mandatory |
| FR11 | Assessment Management | Store and retrieve neighborhood-level accessibility assessment results. | Mandatory |
| FR12 | Assessment Comparison | Compare accessibility results between neighborhoods and analysis scenarios. | Mandatory |
| FR13 | User Access Management | Control database access according to defined user roles. | Mandatory |

The UML Use-case Diagram represents these functional
requirements through actor interactions and use cases.

A functional requirement may be represented by
multiple use cases when separate system operations
are necessary.

## 3. Detailed Non-functional Requirements

| ID | Requirement | Specification |
|---|---|---|
| NFR01 | Data Integrity | Primary keys, foreign keys, unique constraints, and check constraints shall maintain database consistency. |
| NFR02 | Spatial Accuracy | Spatial datasets shall be validated and transformed into a suitable projected coordinate reference system for distance and area calculations. |
| NFR03 | Performance | GiST spatial indexes and appropriate relational indexes shall support efficient spatial and attribute queries. |
| NFR04 | Usability | Database objects, SQL queries, and analytical workflows shall be clearly documented. |
| NFR05 | Security | Database access shall follow role-based permissions. Credentials shall not be published in the GitHub repository. |
| NFR06 | Interoperability | The system shall support PostgreSQL/PostGIS, QGIS, and common GIS data formats. |
| NFR07 | Maintainability | The database structure shall support future updates without unnecessary duplication of data. |
| NFR08 | Reproducibility | Data sources, processing steps, SQL scripts, and analytical assumptions shall be documented. |
| NFR09 | Reliability | Invalid geometries, missing identifiers, and inconsistent relationships shall be identified during data validation. |
| NFR10 | Scalability | The database design shall support additional spatial records and future accessibility assessments. |

Derived attributes shall be calculated dynamically
where appropriate to minimize unnecessary data
duplication and improve consistency.

## 4. Data Requirements

The final conceptual model contains eight strong
entity sets and one dependent weak entity set.

### 4.1. Entity Requirements

| Entity | Entity Type | Required Information | Geometry |
|---|---|---|---|
| Transport Stop | Strong | Identifier, name, transport type, capacity category, operational status, location | Point |
| Transport Route | Strong | Identifier, route code, route name, transport type, operational status, route geometry | MultiLineString |
| Neighborhood | Strong | Identifier, name, district name, administrative boundary | MultiPolygon |
| Residential Building | Strong | Identifier, building type, building geometry | MultiPolygon |
| Pedestrian Segment | Strong | Identifier, starting node, ending node, road type, walkability, geometry | LineString |
| Population Cell | Strong | Identifier, estimated population, reference year, cell geometry | Polygon |
| Pedestrian Node | Strong | Identifier, network connection location | Point |
| Accessibility Assessment | Strong | Identifier, assessment date, scenario, method, distance thresholds, accessible population, total population | Non-spatial |
| Route Stop | Weak | Owner route identifier, stop sequence, referenced stop identifier | Non-spatial |

The final logical relational model consists of
nine database tables.

### 4.2. Route Stop Requirements

Route Stop represents an ordered occurrence of
a transport stop within a transport route.

Its existence and identification depend on
the associated Transport Route entity.

The conceptual model defines two relationships:

- Has Occurrence: Transport Route and Route Stop.
- References: Transport Stop and Route Stop.

The stop_sequence attribute acts as a partial key.

The complete relational primary key consists of:

(route_id, stop_sequence)

Each Route Stop occurrence shall reference exactly
one transport route and one transport stop.

The same physical transport stop may occur more
than once within the same route at different
sequence positions.

Each route record represents a specific ordered
route direction or service pattern.

### 4.3. Data Provenance Requirements

All nine relational tables shall include:

- is_synthetic: Identifies artificial test records.
- data_source: Identifies the original data source
  or synthetic data generation method.

These attributes support transparency,
reproducibility, and separation of real-world
and artificial records.

Synthetic data shall be used for database testing
and shall not be presented as real-world evidence.

### 4.4. Spatial Reference System

The preliminary projected coordinate reference
system is:

WGS 84 / UTM Zone 36N — EPSG:32636.

The final coordinate reference system shall be
confirmed after the study area and input datasets
are finalized.

All spatial datasets shall use a consistent
coordinate reference system during spatial analysis.

## 5. Business Rules

| ID | Business Rule |
|---|---|
| BR01 | Every strong entity shall have a unique identifier. |
| BR02 | A transport route may contain multiple ordered Route Stop occurrences. |
| BR03 | A transport stop may be referenced by multiple Route Stop occurrences. |
| BR04 | Each Route Stop occurrence shall have a positive sequence position that is unique within its associated route. |
| BR05 | Each transport stop shall be assigned to exactly one neighborhood within the study area. |
| BR06 | Each residential building shall be assigned to exactly one neighborhood based on its representative location. |
| BR07 | Each pedestrian segment shall have exactly one starting node and one ending node. |
| BR08 | A pedestrian node may be connected to multiple pedestrian segments. |
| BR09 | Population cells may spatially intersect multiple neighborhoods. |
| BR10 | Each accessibility assessment shall belong to exactly one neighborhood. |
| BR11 | A neighborhood may have multiple accessibility assessments. |
| BR12 | Estimated population values shall not be negative. |
| BR13 | Accessible population shall not exceed total population. |
| BR14 | Accessibility percentages shall be between 0 and 100 when the total population is greater than zero. |
| BR15 | Artificial records shall be clearly distinguished from real-world records. |
| BR16 | Every Route Stop occurrence shall reference exactly one existing transport route and one existing transport stop. |
| BR17 | Invalid or incomplete analysis results shall not be stored as successful accessibility assessments. |
| BR18 | Overlapping accessibility areas shall not result in population double counting. |

## 6. Data Integrity Constraints

### 6.1. Entity Integrity

- Each strong entity shall have a unique identifier.
- Each relational table shall have a primary key.
- Primary key values shall be unique and non-null.
- Mandatory attributes shall not contain null values.
- Route Stop shall use a composite primary key.
- The stop_sequence partial key shall be unique
  within its associated transport route.

### 6.2. Referential Integrity

- Route_Stop records shall reference existing
  transport routes and transport stops.
- Transport stops and residential buildings shall
  reference existing neighborhoods.
- Pedestrian segments shall reference existing
  starting and ending nodes.
- Accessibility assessments shall reference
  existing neighborhoods.
- Mandatory foreign keys shall not contain
  null values.

### 6.3. Domain Integrity

- Population values shall be greater than
  or equal to zero.
- Pedestrian segment lengths shall be greater
  than zero.
- Stop sequence values shall be positive integers.
- Transportation types and capacity categories
  shall use controlled values.
- Walking-distance thresholds shall be positive.
- Accessible population shall not exceed
  total population.
- Accessibility percentages shall be between
  zero and 100 when defined.

### 6.4. Spatial Integrity

- Spatial entities shall use appropriate
  geometry types.
- Geometries shall be valid.
- Spatial datasets shall use compatible
  coordinate reference systems.
- Distance calculations shall use metric units.
- Pedestrian segment endpoints shall correspond
  to their associated network nodes.
- Spatial assignments shall be consistent with
  the selected neighborhood boundaries.
- Population allocation shall account for
  neighborhood boundary intersections.
- Network connectivity shall be evaluated
  before accessibility analysis.

### 6.5. Analytical Integrity

- Accessibility calculations shall use
  documented analytical methods.
- Population estimates shall not be counted
  multiple times.
- Artificial records shall not be unintentionally
  combined with real-world analytical datasets.
- Invalid input data shall be identified before
  successful assessment results are stored.
- Analytical limitations and assumptions shall
  be documented.

## 7. Spatial Analysis Requirements

### 7.1. Public Transport Accessibility

The system shall apply the following default
walking-distance thresholds:

| Transportation Category | Walking-distance Threshold |
|---|---:|
| Low-capacity public transportation | 500 meters |
| High-capacity public transportation | 1000 meters |

Low-capacity public transportation may include
bus and tram services.

High-capacity public transportation may include
metro and railway services.

The final classification shall follow the adopted
SDG methodology and available transportation data.

Alternative thresholds may be used for scenario
analysis and shall be documented separately.

### 7.2. Network Analysis

The pedestrian network shall be represented by
nodes and segments.

Segment lengths shall provide the distance-based
walking costs.

Residential locations, population cell
representative points, and transport stops
shall be connected to the pedestrian network
using a documented spatial matching procedure.

Shortest-path or network-distance calculations
shall be used where suitable network data
are available.

The start and end roles of pedestrian segments
define network topology and do not necessarily
indicate one-way pedestrian movement.

Any simplified distance-based approximation
shall be explicitly documented and distinguished
from network-based accessibility analysis.

### 7.3. Population Accessibility

Accessible population shall be estimated using
the spatial distribution of population and
the calculated accessibility areas or accessible
representative points.

Overlapping accessibility areas shall not result
in double counting.

Population allocation across neighborhood
boundaries shall follow a documented and
consistent method.

The accessibility percentage shall be calculated as:

Accessibility (%) = (Accessible Population / Total Population) × 100

If the total population is zero, the accessibility
percentage shall be reported as undefined.

The calculated percentage represents a spatial
estimate related to SDG Indicator 11.2.1 rather
than an official indicator value.

### 7.4. Accessibility Assessment

Each assessment shall record:

- Associated neighborhood.
- Assessment date.
- Scenario identifier or name.
- Analysis method.
- Low-capacity distance threshold.
- High-capacity distance threshold.
- Estimated accessible population.
- Estimated total population.
- Data provenance information.

Accessibility percentage shall be treated
as a derived value.

Multiple assessments shall support comparisons
between neighborhoods, analysis dates,
methodologies, and scenarios.

### 7.5. Underserved Area Identification

The system shall support the identification
of neighborhoods and residential locations
with insufficient public transport accessibility.

Accessibility results may be ranked or compared
to identify areas requiring further investigation.

Any classification threshold used to identify
underserved neighborhoods shall be documented.

Low accessibility values shall be interpreted
as spatial decision-support information rather
than definitive evidence of transportation
inequality.

### 7.6. Scenario Evaluation

The optional scenario evaluation functionality
may assess potential accessibility improvements
associated with proposed transport stops.

Scenario results shall be distinguished from
existing transportation conditions.

Proposed infrastructure shall not be presented
as operational public transportation infrastructure.

## 8. Requirements Traceability

### 8.1. Actor-Based Traceability

| Actor | Associated Functional Requirements |
|---|---|
| Database Administrator | FR01, FR02, FR03, FR04, FR08, FR10, FR12, FR13 |
| GIS Analyst | FR01, FR02, FR03, FR04, FR05, FR06, FR07, FR08, FR09, FR10, FR11, FR12 |
| Transportation Planner | FR04, FR08, FR09, FR12 |
| Authorized Viewer | FR04, FR08, FR12 |

Actor permissions shall remain consistent with
the access rules defined in the Actors and
Stakeholders document.

Authorized Viewer represents common viewing
functionality in the UML Use-case Diagram.

Actor generalization represents shared viewing
capabilities and does not grant unrestricted
database modification permissions.

### 8.2. Functional Requirements and Data Components

| Requirement | Main Supporting Data Components |
|---|---|
| FR01 | Transport Stop, Neighborhood |
| FR02 | Transport Route, Route Stop, Transport Stop |
| FR03 | All nine relational tables |
| FR04 | Transport Stop, Neighborhood |
| FR05 | Transport Stop, Residential Building, Pedestrian Node, Pedestrian Segment |
| FR06 | Neighborhood, Residential Building, Accessibility Assessment |
| FR07 | Population Cell, Transport Stop, Pedestrian Network, Accessibility Assessment |
| FR08 | Spatial entities and Accessibility Assessment |
| FR09 | Transport Stop, Pedestrian Network, Population Cell, Accessibility Assessment |
| FR10 | Pedestrian Node, Pedestrian Segment |
| FR11 | Accessibility Assessment, Neighborhood |
| FR12 | Accessibility Assessment, Neighborhood |
| FR13 | PostgreSQL roles and permissions |

### 8.3. UML Traceability

| UML Model | Purpose | Related Requirements |
|---|---|---|
| Use-case Diagram | Represents system functionality and actor interactions | FR01–FR13 |
| Class Diagram | Represents data classes, attributes, operations, associations, and analytical services | FR01–FR12 |
| Sequence Diagram | Represents the accessibility assessment workflow and alternative validation scenarios | FR03, FR05, FR07, FR08, FR11 |

The final UML Use-case Diagram contains four
actors and fifteen use cases.

The final UML Class Diagram contains nine data
classes and one analytical service class.

The AccessibilityService class represents
software functionality and does not introduce
an additional database table.

The UML Sequence Diagram contains five
participants and illustrates the interaction
between the GIS Analyst, QGIS interface,
AccessibilityService, PostgreSQL/PostGIS,
and Network Analysis Engine.

## 9. Acceptance Criteria

The system design and implementation shall be
evaluated according to the following criteria.

| ID | Acceptance Criterion |
|---|---|
| AC01 | The conceptual ER model contains eight strong entities and one weak entity. |
| AC02 | Entity attributes, keys, eight relationships, cardinalities, and participation constraints are documented. |
| AC03 | The logical database design contains nine relational tables. |
| AC04 | Each table contains at least 200 artificial test records during database implementation. |
| AC05 | At least one real-world dataset is integrated. |
| AC06 | At least five SQL queries demonstrate the applicability of the database design. |
| AC07 | Spatial data and query results can be visualized in QGIS. |
| AC08 | Accessibility calculations prevent population double counting. |
| AC09 | Artificial and real-world records are clearly distinguished. |
| AC10 | The ER diagram, UML diagrams, relational schema, and implemented database remain consistent. |
| AC11 | Data sources, assumptions, and methodological limitations are documented. |
| AC12 | Three UML diagrams are provided: Use-case, Class, and Sequence diagrams. |
| AC13 | Route Stop occurrences are uniquely identified by route_id and stop_sequence. |
| AC14 | Invalid or incomplete input data are handled through a documented validation procedure. |

### 9.1. Design Acceptance Status

| Design Component | Status |
|---|---|
| Mini-world definition | Completed |
| Actors and stakeholders | Completed |
| Detailed requirements | Completed |
| Conceptual ER model | Completed |
| Logical relational schema | Completed |
| UML Use-case Diagram | Completed |
| UML Class Diagram | Completed |
| UML Sequence Diagram | Completed |
| Physical database implementation | Planned for Week 3 |
| Synthetic data generation | Planned for Week 3 |
| Real-world data integration | Planned for Week 3 |
| SQL query execution | Planned for Week 3 |
| Analytical validation | Pending implementation |

Completion of the conceptual design does not
indicate that the physical database or
analytical functionality has already been
implemented and validated.

## 10. System Limitations

The system focuses on spatial public
transportation accessibility.

It does not provide:

- Real-time vehicle tracking.
- Ticketing or payment services.
- Individual passenger monitoring.
- Real-time navigation services.
- Traffic prediction.
- Individual mobility profiling.

Accessibility estimates depend on the
availability, completeness, and accuracy
of transportation, pedestrian network,
and population datasets.

The system does not claim to reproduce all
demographic, temporal, affordability, or
physical accessibility dimensions of the
official SDG Indicator 11.2.1.

The results are intended for academic analysis
and decision support rather than official
statistical reporting.

## 11. Relationship with System Design

The requirements defined in this document
provide the basis for:

- Conceptual Entity-Relationship Diagram.
- Logical Relational Database Schema.
- UML Use-case Diagram.
- UML Class Diagram.
- UML Sequence Diagram.
- PostgreSQL/PostGIS Database Implementation.
- Spatial Queries and Accessibility Analysis.

All subsequent design components shall remain
consistent with the defined mini-world and
system requirements.

### 11.1. Conceptual ER Model

![Conceptual ER Diagram](Diagrams/ER_Diagram.png)

**Figure 1.** Conceptual Entity-Relationship
model supporting the data requirements and
structural constraints of the proposed system.

### 11.2. Functional System Model

![UML Use-case Diagram](Diagrams/Use_Case_Diagram.png)

**Figure 2.** UML use-case diagram representing
functional requirements and system actor
interactions.

### 11.3. Static System Model

![UML Class Diagram](Diagrams/Class_Diagram.png)

**Figure 3.** UML class diagram representing
the proposed static software structure and
analytical service functionality.

### 11.4. Dynamic System Model

![UML Sequence Diagram](Diagrams/Sequence_Diagram.png)

**Figure 4.** UML sequence diagram representing
the accessibility assessment workflow,
data validation, and alternative scenarios.

## 12. Requirements and Design Summary

| Component | Quantity |
|---|---:|
| Functional requirements | 13 |
| Non-functional requirements | 10 |
| Business rules | 18 |
| Acceptance criteria | 14 |
| System actors | 4 |
| Strong entities | 8 |
| Weak entities | 1 |
| Total conceptual entities | 9 |
| Conceptual relationships | 8 |
| Proposed relational tables | 9 |
| UML diagrams | 3 |
| UML use cases | 15 |
| UML classes | 10 |
| Sequence diagram participants | 5 |
| Minimum planned synthetic records | 1800 |

## 13. Related Project Documents

- [Mini-world Definition](Mini_World_Definition.md)
- [Actors and Stakeholders](Actors_and_Stakeholders.md)
- [Entities and Attributes](Entities_and_Attributes.md)
- [Cardinality and Participation Constraints](Cardinality_and_Participation.md)
- [Relational Schema](Relational_Schema.md)
- [System Design Diagrams](Diagrams/README.md)

## 14. Conclusion

The detailed requirements establish a consistent
foundation for the conceptual design, logical
database structure, and subsequent physical
implementation of the proposed system.

The integration of spatial data management,
pedestrian network analysis, and population
accessibility estimation supports the academic
investigation of public transportation
accessibility in Ankara.

The requirements also establish the necessary
integrity, reproducibility, and transparency
principles for the subsequent database
implementation and analytical evaluation.
