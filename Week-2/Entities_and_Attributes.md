
# Entities and Attributes

## 1. Introduction

This document defines the entity sets, attributes,
identifiers, data domains, and preliminary data
types of the proposed GIS-Based Public
Transportation Accessibility and Management System.

The conceptual model contains eight strong entity
sets and one dependent weak entity set named
Route Stop.

The final conceptual ER model consists of nine
entity sets and eight relationship sets.

Route Stop represents ordered stop occurrences
within a transport route and supports repeated
visits to the same transport stop.

The proposed PostgreSQL/PostGIS data types are
provided to support the subsequent logical
database design.

## 2. Attribute Classification

The following classifications are used:

- PK: Primary Key
- Partial Key: Identifier of a weak entity within its owner entity
- FK: Foreign Key in the relational implementation
- Simple: Atomic descriptive attribute
- Spatial: Geometry attribute
- Derived: Attribute calculated from other values

## 3. Entity Definitions

### E01 – Transport Stop

Represents public transportation access points
within the selected study area.

| Attribute | Data Type | Classification | Description |
|---|---|---|---|
| stop_id | BIGINT | PK | Unique stop identifier |
| stop_name | VARCHAR(150) | Simple | Name of the stop |
| transport_type | VARCHAR(30) | Simple | Transportation mode |
| capacity_category | VARCHAR(20) | Simple | Low or high capacity |
| operational_status | VARCHAR(20) | Simple | Operational status |
| geom | GEOMETRY(Point) | Spatial | Stop location |

Each stop is associated with exactly one
neighborhood and may be referenced by multiple
Route Stop occurrences.

### E02 – Transport Route

Represents public transportation routes operating
within the study area.

| Attribute | Data Type | Classification | Description |
|---|---|---|---|
| route_id | BIGINT | PK | Unique route identifier |
| route_code | VARCHAR(30) | Simple | Public route code |
| route_name | VARCHAR(150) | Simple | Route name |
| transport_type | VARCHAR(30) | Simple | Transportation mode |
| operational_status | VARCHAR(20) | Simple | Operational status |
| geom | GEOMETRY(MultiLineString) | Spatial | Route geometry |
| route_length_m | DOUBLE PRECISION | Derived | Route length in meters |

Each route may contain multiple ordered Route
Stop occurrences.

Each route record represents a specific ordered
route direction or service pattern.

### E03 – Neighborhood

Represents administrative neighborhood boundaries
within the selected study area.

| Attribute | Data Type | Classification | Description |
|---|---|---|---|
| neighborhood_id | BIGINT | PK | Unique neighborhood identifier |
| neighborhood_name | VARCHAR(100) | Simple | Neighborhood name |
| district_name | VARCHAR(100) | Simple | Associated district name |
| geom | GEOMETRY(MultiPolygon) | Spatial | Administrative boundary |
| area_m2 | DOUBLE PRECISION | Derived | Neighborhood area |

A neighborhood may contain multiple transport
stops and residential buildings and may have
multiple accessibility assessments.

A neighborhood may also spatially intersect
multiple population cells.

### E04 – Residential Building

Represents buildings identified as residential
within the study area.

| Attribute | Data Type | Classification | Description |
|---|---|---|---|
| building_id | BIGINT | PK | Unique building identifier |
| building_type | VARCHAR(50) | Simple | Residential building category |
| geom | GEOMETRY(MultiPolygon) | Spatial | Building footprint |
| footprint_area_m2 | DOUBLE PRECISION | Derived | Building footprint area |

Each residential building is assigned to exactly
one neighborhood based on its representative
location.

### E05 – Pedestrian Segment

Represents a segment of the walkable transportation
network.

| Attribute | Data Type | Classification | Description |
|---|---|---|---|
| segment_id | BIGINT | PK | Unique segment identifier |
| road_type | VARCHAR(50) | Simple | Road or path category |
| walkable | BOOLEAN | Simple | Pedestrian access status |
| geom | GEOMETRY(LineString) | Spatial | Segment geometry |
| length_m | DOUBLE PRECISION | Derived | Segment length in meters |

Each segment has exactly one starting node
and one ending node.

The segment length provides the distance-based
cost for pedestrian network analysis.

The start and end roles define network topology
and do not necessarily indicate one-way
pedestrian movement.

### E06 – Population Cell

Represents a spatial population grid cell.

| Attribute | Data Type | Classification | Description |
|---|---|---|---|
| cell_id | BIGINT | PK | Unique population cell identifier |
| population_estimate | DOUBLE PRECISION | Simple | Estimated population |
| reference_year | SMALLINT | Simple | Population reference year |
| geom | GEOMETRY(Polygon) | Spatial | Population cell boundary |
| population_density | DOUBLE PRECISION | Derived | Estimated population per square kilometer |

Population cells may intersect multiple
neighborhoods.

Population allocation shall be performed using
a documented spatial allocation method.

Population estimates shall be allocated without
double counting overlapping accessibility areas.

### E07 – Pedestrian Node

Represents a connection point within the
pedestrian network.

| Attribute | Data Type | Classification | Description |
|---|---|---|---|
| node_id | BIGINT | PK | Unique network node identifier |
| geom | GEOMETRY(Point) | Spatial | Network node location |

A pedestrian node may participate in multiple
pedestrian segments as a starting or ending node.

The node geometry shall be spatially consistent
with the corresponding segment endpoints.

### E08 – Accessibility Assessment

Represents the results of an accessibility
assessment performed for a neighborhood.

| Attribute | Data Type | Classification | Description |
|---|---|---|---|
| assessment_id | BIGINT | PK | Unique assessment identifier |
| assessment_date | DATE | Simple | Date of analysis |
| scenario_name | VARCHAR(100) | Simple | Analysis scenario |
| analysis_method | VARCHAR(50) | Simple | Accessibility calculation method |
| low_capacity_threshold_m | INTEGER | Simple | Low-capacity walking threshold |
| high_capacity_threshold_m | INTEGER | Simple | High-capacity walking threshold |
| accessible_population | DOUBLE PRECISION | Simple | Estimated accessible population |
| total_population | DOUBLE PRECISION | Simple | Total estimated population |
| accessibility_percentage | DOUBLE PRECISION | Derived | Accessible population percentage |

Each assessment belongs to exactly one
neighborhood.

Accessibility assessments are non-spatial
entities associated with neighborhood geometries.

Multiple assessments may be stored for different
dates, analytical methods, distance thresholds,
and transportation scenarios.

The default walking-distance thresholds are
500 meters for low-capacity transportation
and 1000 meters for high-capacity transportation.

The calculated accessibility percentage represents
a spatial estimate related to SDG 11.2.1 rather
than an official indicator value.

## 4. Dependent Entity Definition

### E09 – Route Stop

Route Stop represents an ordered occurrence
of a transport stop within a transport route.

It is modeled as a weak entity whose existence
and identification depend on Transport Route.

| Attribute | Data Type | Classification | Description |
|---|---|---|---|
| stop_sequence | INTEGER | Partial Key | Ordered position within a route |

The conceptual model defines two relationships
for the Route Stop entity.

### 4.1. Has Occurrence

- Participating entities: Transport Route and Route Stop.
- Cardinality: 1:N.
- Transport Route: (0,N), Partial participation.
- Route Stop: (1,1), Total participation.
- Relationship type: Identifying relationship.

Each Route Stop occurrence belongs to exactly
one Transport Route.

A Transport Route may contain multiple ordered
Route Stop occurrences.

### 4.2. References

- Participating entities: Transport Stop and Route Stop.
- Cardinality: 1:N.
- Transport Stop: (0,N), Partial participation.
- Route Stop: (1,1), Total participation.

Each Route Stop occurrence references exactly
one Transport Stop.

A Transport Stop may be referenced by multiple
Route Stop occurrences.

### 4.3. Relational Implementation

The weak entity is transformed into the
Route_Stop relational table.

| Attribute | Data Type | Constraint |
|---|---|---|
| route_id | BIGINT | PK component, FK |
| stop_sequence | INTEGER | PK component |
| stop_id | BIGINT | FK, Not Null |

The composite primary key consists of:

(route_id, stop_sequence)

The composite key uniquely identifies each
ordered stop occurrence within a route.

This design allows a route to visit the same
stop more than once at different sequence
positions.

The Route Stop entity resolves the conceptual
many-to-many association between transport
routes and transport stops while preserving
the order of stop occurrences.

## 5. Preliminary Foreign Keys

Foreign keys are introduced during the
transformation from the conceptual ER model
to the relational schema.

| Table | Foreign Key | Referenced Table |
|---|---|---|
| Transport_Stop | neighborhood_id | Neighborhood |
| Residential_Building | neighborhood_id | Neighborhood |
| Pedestrian_Segment | start_node_id | Pedestrian_Node |
| Pedestrian_Segment | end_node_id | Pedestrian_Node |
| Accessibility_Assessment | neighborhood_id | Neighborhood |
| Route_Stop | route_id | Transport_Route |
| Route_Stop | stop_id | Transport_Stop |

All mandatory foreign keys shall reference
existing records and shall not contain
null values.

The spatial intersection relationship between
Neighborhood and Population Cell is calculated
dynamically using PostGIS spatial operations.

## 6. Derived Attributes

The following attributes are calculated from
existing descriptive or spatial information.

| Entity | Derived Attribute | Calculation |
|---|---|---|
| Transport Route | route_length_m | Length of route geometry |
| Neighborhood | area_m2 | Area of neighborhood geometry |
| Residential Building | footprint_area_m2 | Area of building geometry |
| Pedestrian Segment | length_m | Length of segment geometry |
| Population Cell | population_density | Population / cell area in km2 |
| Accessibility Assessment | accessibility_percentage | Accessible population / total population x 100 |

Distance and area calculations shall use
a suitable projected coordinate reference system.

Accessibility percentage is undefined when
the total population equals zero.

Derived attributes are represented by
dashed ellipses in the conceptual ER diagram.

They may be calculated dynamically through
SQL queries, views, or generated values
where appropriate.

This approach minimizes unnecessary data
duplication and improves consistency.

## 7. Attribute Domains

The following preliminary domain constraints
will be applied:

- Primary keys: Unique and non-null.
- Partial keys: Unique within the associated owner entity.
- Transport type: Controlled transportation modes.
- Capacity category: Low or High.
- Operational status: Controlled status values.
- Population estimate: Greater than or equal to zero.
- Reference year: Valid population reference year.
- Stop sequence: Positive integer.
- Segment length: Greater than zero.
- Walking thresholds: Positive integers.
- Total population: Greater than or equal to zero.
- Accessible population: Between zero and total population.
- Accessibility percentage: Between 0 and 100, or undefined.
- Spatial geometries: Valid and consistent with the selected CRS.

## 8. Data Provenance

All nine relational tables will include common
metadata attributes to distinguish artificial
records from real-world records.

| Attribute | Data Type | Description |
|---|---|---|
| is_synthetic | BOOLEAN | Identifies artificial test records |
| data_source | TEXT | Original source or generation method |

These metadata attributes support transparency,
data quality assessment, and reproducibility.

They are included in the logical relational
schema as implementation-level attributes.

Synthetic and real-world records shall be
clearly distinguished during database queries
and accessibility assessments.

## 9. Spatial Reference System

A suitable projected coordinate reference system
will be selected for the Ankara study area.

EPSG:32636 (WGS 84 / UTM Zone 36N) is proposed
for metric distance and area calculations.

The final selection will be confirmed after
the study area and input datasets are finalized.

All spatial datasets shall be transformed
into a consistent coordinate reference system
before spatial analysis.

## 10. Conceptual Modeling Principles

The conceptual ER diagram follows the Chen
notation introduced in the course materials:

- Rectangles represent strong entity sets.
- Double rectangles represent weak entity sets.
- Diamonds represent relationship sets.
- Double diamonds represent identifying relationships.
- Ellipses represent attributes.
- Underlined attributes represent primary keys.
- Dashed underlining represents partial keys.
- Dashed ellipses represent derived attributes.
- Single lines represent partial participation.
- Double lines represent total participation.
- Minimum and maximum values represent participation constraints.

Route Stop is modeled as a weak entity,
and Has Occurrence is its identifying
relationship with Transport Route.

Foreign keys and PostgreSQL-specific data types
are detailed in the logical relational schema.

## 11. Final Entity Summary

| Entity ID | Entity Name | Entity Type | Spatial Representation |
|---|---|---|---|
| E01 | Transport Stop | Strong | Point |
| E02 | Transport Route | Strong | MultiLineString |
| E03 | Neighborhood | Strong | MultiPolygon |
| E04 | Residential Building | Strong | MultiPolygon |
| E05 | Pedestrian Segment | Strong | LineString |
| E06 | Population Cell | Strong | Polygon |
| E07 | Pedestrian Node | Strong | Point |
| E08 | Accessibility Assessment | Strong | Non-spatial |
| E09 | Route Stop | Weak | Non-spatial |

### Design Summary

| Component | Quantity |
|---|---:|
| Strong entities | 8 |
| Weak entities | 1 |
| Total conceptual entities | 9 |
| Conceptual relationships | 8 |
| Spatial entities | 7 |
| Non-spatial entities | 2 |
| Proposed relational tables | 9 |
| Derived attributes | 6 |

The AccessibilityService class defined in the
UML Class Diagram represents analytical software
functionality and does not constitute an
additional database entity or relational table.

## 12. Related Design Documents

- [Mini-world Definition](Mini_World_Definition.md)
- [Requirements II](Requirements_II.md)
- [Cardinality and Participation](Cardinality_and_Participation.md)
- [Relational Schema](Relational_Schema.md)
- [Conceptual ER Diagram](Diagrams/ER_Diagram.svg)
- [UML Class Diagram](Diagrams/Class_Diagram.svg)
- [System Design Diagrams](Diagrams/README.md)

## 13. Reference

Anbaroglu, B. Entity-Relationship (ER) Model.
Geospatial Data Management (GMT 351).
Hacettepe University, Department of Geomatics
Engineering. Course lecture materials.
