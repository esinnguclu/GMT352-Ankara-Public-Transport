
# Entities and Attributes

## 1. Introduction

This document defines the entity sets, attributes,
identifiers, data domains, and preliminary data
types of the proposed GIS-Based Public
Transportation Accessibility and Management System.

The conceptual model contains eight main entity
sets and one many-to-many relationship with
a descriptive relationship attribute.

The proposed PostgreSQL/PostGIS data types are
provided to support the subsequent logical
database design.

## 2. Attribute Classification

The following classifications are used:

- PK: Primary Key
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

Each stop is associated with one neighborhood
and may be served by multiple transport routes.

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

Each route may serve multiple transport stops.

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

### E04 – Residential Building

Represents buildings identified as residential
within the study area.

| Attribute | Data Type | Classification | Description |
|---|---|---|---|
| building_id | BIGINT | PK | Unique building identifier |
| building_type | VARCHAR(50) | Simple | Residential building category |
| geom | GEOMETRY(MultiPolygon) | Spatial | Building footprint |
| footprint_area_m2 | DOUBLE PRECISION | Derived | Building footprint area |

Each residential building is assigned to one
neighborhood based on its representative location.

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

### E07 – Pedestrian Node

Represents a connection point within the
pedestrian network.

| Attribute | Data Type | Classification | Description |
|---|---|---|---|
| node_id | BIGINT | PK | Unique network node identifier |
| geom | GEOMETRY(Point) | Spatial | Network node location |

A pedestrian node may participate in multiple
pedestrian segments as a starting or ending node.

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

## 4. Relationship Attribute

### Serves Relationship

Transport Route and Transport Stop participate
in a many-to-many relationship.

The relationship has the following descriptive
attribute:

| Attribute | Data Type | Description |
|---|---|---|
| stop_sequence | INTEGER | Ordered position of a stop along a route |

During logical database design, this relationship
will be implemented through the Route_Stop table.

| Attribute | Data Type | Constraint |
|---|---|---|
| route_id | BIGINT | PK component, FK |
| stop_sequence | INTEGER | PK component |
| stop_id | BIGINT | FK |

The composite primary key consists of
route_id and stop_sequence.

This design allows a route to visit the same
stop more than once at different sequence
positions.

Each route record represents a specific ordered
route direction or service pattern.

## 5. Preliminary Foreign Keys

Foreign keys will be introduced during the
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

Derived attributes will be represented by
dashed ellipses in the conceptual ER diagram.

They may be calculated dynamically or
implemented as generated values where appropriate.

## 7. Attribute Domains

The following preliminary domain constraints
will be applied:

- Identifiers: Unique and non-null.
- Transport type: Controlled transportation modes.
- Capacity category: Low or High.
- Operational status: Controlled status values.
- Population estimate: Greater than or equal to zero.
- Reference year: Valid population reference year.
- Stop sequence: Positive integer.
- Segment length: Greater than zero.
- Walking thresholds: Positive integers.
- Accessible population: Between zero and total population.
- Accessibility percentage: Between 0 and 100, or undefined.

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

## 9. Spatial Reference System

A suitable projected coordinate reference system
will be selected for the Ankara study area.

EPSG:32636 (WGS 84 / UTM Zone 36N) is proposed
for metric distance and area calculations.

The final selection will be confirmed after
the study area and input datasets are finalized.

## 10. Conceptual Modeling Principles

The conceptual ER diagram will follow the
notation introduced in the course materials:

- Rectangles represent entity sets.
- Diamonds represent relationship sets.
- Ellipses represent attributes.
- Underlined attributes represent primary keys.
- Dashed ellipses represent derived attributes.
- Relationship edges represent cardinality and
  participation constraints.

Foreign keys and PostgreSQL-specific data types
will be detailed in the logical relational schema.

## 11. Reference

Anbaroglu, B. Entity-Relationship (ER) Model.
Geospatial Data Management (GMT 351).
Hacettepe University, Department of Geomatics
Engineering. Course lecture materials.
