
# Requirements – II

## 1. Introduction

This document extends the preliminary requirements defined in Week 1 and provides detailed specifications for the conceptual and logical design of the GIS-Based Public Transportation Accessibility and Management System in Ankara, Türkiye.

The requirements are based on the defined mini-world, system actors, stakeholder needs, and SDG Indicator 11.2.1.

## 2. Detailed Functional Requirements

| ID | Requirement | Description | Priority |
|---|---|---|---|
| FR01 | Transport Stop Management | Add, update, delete, and retrieve public transport stop records. | Mandatory |
| FR02 | Transport Route Management | Manage transport routes and their ordered relationships with transport stops. | Mandatory |
| FR03 | Spatial Data Management | Import, store, validate, and manage spatial and non-spatial datasets. | Mandatory |
| FR04 | Transport Stop Search | Retrieve transport stops according to location, neighborhood, and transportation type. | Mandatory |
| FR05 | Accessibility Analysis | Calculate walking distances between residential locations and public transport stops using the pedestrian network. | Mandatory |
| FR06 | Underserved Area Identification | Identify residential areas and neighborhoods with insufficient public transport accessibility. | Mandatory |
| FR07 | SDG Indicator Estimation | Estimate the proportion of the population with convenient access to public transportation. | Mandatory |
| FR08 | Spatial Visualization | Display transportation infrastructure, population distribution, and accessibility results in QGIS. | Mandatory |
| FR09 | Scenario Evaluation | Evaluate potential improvements associated with proposed transport stops. | Optional |
| FR10 | Pedestrian Network Management | Maintain pedestrian nodes, segments, connectivity, and walking-distance costs. | Mandatory |
| FR11 | Assessment Management | Store and retrieve neighborhood-level accessibility assessment results. | Mandatory |
| FR12 | Assessment Comparison | Compare accessibility results between neighborhoods and analysis scenarios. | Mandatory |
| FR13 | User Access Management | Control database access according to defined user roles. | Mandatory |

## 3. Detailed Non-functional Requirements

| ID | Requirement | Specification |
|---|---|---|
| NFR01 | Data Integrity | Primary keys, foreign keys, unique constraints, and check constraints shall maintain database consistency. |
| NFR02 | Spatial Accuracy | Spatial datasets shall be validated and transformed into a suitable projected coordinate reference system for distance calculations. |
| NFR03 | Performance | Spatial indexes and appropriate relational indexes shall support efficient spatial and attribute queries. |
| NFR04 | Usability | Database objects, SQL queries, and analytical workflows shall be clearly documented. |
| NFR05 | Security | Database access shall follow role-based permissions. Credentials shall not be published in the GitHub repository. |
| NFR06 | Interoperability | The system shall support PostgreSQL/PostGIS, QGIS, and common GIS data formats. |
| NFR07 | Maintainability | The database structure shall support future updates without unnecessary duplication of data. |
| NFR08 | Reproducibility | Data sources, processing steps, SQL scripts, and analytical assumptions shall be documented. |
| NFR09 | Reliability | Invalid geometries, missing identifiers, and inconsistent relationships shall be identified during data validation. |
| NFR10 | Scalability | The database design shall support additional spatial records and future accessibility assessments. |

## 4. Data Requirements

The system shall contain eight main entity sets.

| Entity | Required Information | Geometry |
|---|---|---|
| Transport Stop | Identifier, name, transport type, capacity category, location | Point |
| Transport Route | Identifier, route code, route name, transport type, route geometry | LineString |
| Neighborhood | Identifier, name, administrative boundary | Polygon or MultiPolygon |
| Residential Building | Identifier, building type, building geometry | Polygon or MultiPolygon |
| Pedestrian Segment | Identifier, starting node, ending node, length, walkability, geometry | LineString |
| Population Cell | Identifier, estimated population, reference year, cell geometry | Polygon |
| Pedestrian Node | Identifier, network connection location | Point |
| Accessibility Assessment | Identifier, assessment date, scenario, method, distance thresholds, accessible population, total population | Non-spatial |

The many-to-many relationship between Transport Stop and Transport Route shall be implemented through an additional Route_Stop table.

The Route_Stop table shall store route identifiers, stop identifiers, and stop sequence information.

## 5. Business Rules

- BR01: Every entity shall have a unique identifier.
- BR02: A transport route may serve multiple transport stops.
- BR03: A transport stop may be served by multiple transport routes.
- BR04: Each route-stop occurrence shall have a valid sequence position within its route.
- BR05: Each transport stop shall be assigned to one neighborhood within the study area.
- BR06: Each residential building shall be assigned to one neighborhood based on its representative location.
- BR07: Each pedestrian segment shall have exactly one starting node and one ending node.
- BR08: A pedestrian node may be connected to multiple pedestrian segments.
- BR09: Population cells may spatially intersect multiple neighborhoods.
- BR10: Each accessibility assessment shall belong to exactly one neighborhood.
- BR11: A neighborhood may have multiple accessibility assessments.
- BR12: Estimated population values shall not be negative.
- BR13: Accessible population shall not exceed total population.
- BR14: Accessibility percentages shall be between 0 and 100 when the total population is greater than zero.
- BR15: Artificial records shall be clearly distinguished from real-world records.

## 6. Data Integrity Constraints

### 6.1. Entity Integrity

- Each entity shall have a primary key.
- Primary key values shall be unique and non-null.
- Mandatory attributes shall not contain null values.

### 6.2. Referential Integrity

- Route_Stop records shall reference existing transport routes and transport stops.
- Transport stops and residential buildings shall reference existing neighborhoods.
- Pedestrian segments shall reference existing starting and ending nodes.
- Accessibility assessments shall reference existing neighborhoods.

### 6.3. Domain Integrity

- Population values shall be greater than or equal to zero.
- Pedestrian segment lengths shall be greater than zero.
- Stop sequence values shall be positive integers.
- Transportation types and capacity categories shall use controlled values.
- Walking-distance thresholds shall be positive.
- Accessible population shall not exceed total population.

### 6.4. Spatial Integrity

- Spatial entities shall use appropriate geometry types.
- Geometries shall be valid.
- Spatial datasets shall use compatible coordinate reference systems.
- Distance calculations shall use metric units.
- Pedestrian segment endpoints shall correspond to their associated network nodes.
- Spatial assignments shall be consistent with the selected neighborhood boundaries.

## 7. Spatial Analysis Requirements

### 7.1. Public Transport Accessibility

The system shall apply the following standard walking-distance thresholds:

- 500 meters for low-capacity public transportation.
- 1,000 meters for high-capacity public transportation.

Alternative thresholds may be used for scenario analysis and shall be documented separately.

### 7.2. Network Analysis

The pedestrian network shall be represented by nodes and segments.

Segment lengths shall provide the walking-distance costs.

Residential locations, population cell representative points, and transport stops shall be connected to the pedestrian network using a documented spatial matching procedure.

Shortest-path or network-distance calculations shall be used where suitable network data are available.

Any simplified distance-based approximation shall be explicitly documented.

### 7.3. Population Accessibility

Accessible population shall be estimated using the spatial distribution of population and the calculated accessibility areas or accessible representative points.

Overlapping accessibility areas shall not result in double counting.

Population allocation across neighborhood boundaries shall follow a documented and consistent method.

The accessibility percentage shall be calculated as:

Accessibility (%) = (Accessible Population / Total Population) × 100

If the total population is zero, the accessibility percentage shall be reported as undefined.

### 7.4. Accessibility Assessment

Each assessment shall record:

- Associated neighborhood
- Assessment date
- Scenario identifier or name
- Analysis method
- Low-capacity distance threshold
- High-capacity distance threshold
- Estimated accessible population
- Estimated total population

Accessibility percentage shall be treated as a derived value.

## 8. Requirements Traceability

| Actor | Associated Functional Requirements |
|---|---|
| Database Administrator | FR01, FR02, FR03, FR04, FR08, FR10, FR12, FR13 |
| GIS Analyst | FR01, FR02, FR03, FR04, FR05, FR06, FR07, FR08, FR09, FR10, FR11, FR12 |
| Transportation Planner | FR04, FR08, FR09, FR12 |
| Authorized Viewer | FR04, FR08, FR12 |

Actor permissions shall remain consistent with the access rules defined in the Actors and Stakeholders document.

## 9. Acceptance Criteria

The system design and implementation shall be evaluated according to the following criteria:

- AC01: The conceptual ER model contains eight main entity sets.
- AC02: Entity attributes, keys, relationships, cardinalities, and participation constraints are documented.
- AC03: The logical database design contains nine relational tables.
- AC04: Each table contains at least 200 artificial test records during database implementation.
- AC05: At least one real-world dataset is integrated.
- AC06: At least five SQL queries demonstrate the applicability of the database design.
- AC07: Spatial data and query results can be visualized in QGIS.
- AC08: Accessibility calculations prevent population double counting.
- AC09: Artificial and real-world records are clearly distinguished.
- AC10: The ER diagram, UML diagrams, relational schema, and implemented database remain consistent.
- AC11: Data sources, assumptions, and methodological limitations are documented.

## 10. System Limitations

The system focuses on spatial public transportation accessibility.

It does not provide real-time vehicle tracking, ticketing, passenger monitoring, or real-time navigation services.

Accessibility estimates depend on the availability, completeness, and accuracy of transportation, pedestrian network, and population datasets.

The system does not claim to reproduce all demographic, temporal, affordability, or physical accessibility dimensions of the official SDG Indicator 11.2.1.

The results are intended for academic analysis and decision support rather than official statistical reporting.

## 11. Relationship with System Design

The requirements defined in this document provide the basis for:

- Conceptual Entity-Relationship Diagram
- Logical Relational Database Schema
- UML Use-case Diagram
- UML Class Diagram
- UML Sequence Diagram
- PostgreSQL/PostGIS Database Implementation
- Spatial Queries and Accessibility Analysis

All subsequent design components shall remain consistent with the defined mini-world and system requirements.
