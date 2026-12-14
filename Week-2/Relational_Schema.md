
# Relational Database Schema

## 1. Introduction

This document presents the logical relational
database schema derived from the conceptual
Entity-Relationship model of the GIS-Based
Public Transportation Accessibility and
Management System in Ankara, Türkiye.

The relational model consists of eight main
entity tables and one dependent associative
table representing ordered route-stop occurrences.

The database is designed for implementation
using PostgreSQL and PostGIS.

## 2. Relational Schema Notation

- PK: Primary Key
- FK: Foreign Key
- NN: Not Null
- CK: Check Constraint
- Derived: Calculated attribute

## 3. Table Definitions

### T01 – Neighborhood

| Attribute | Data Type | Constraint |
|---|---|---|
| neighborhood_id | BIGINT | PK |
| neighborhood_name | VARCHAR(100) | NN |
| district_name | VARCHAR(100) | NN |
| geom | GEOMETRY(MultiPolygon,32636) | NN |
| is_synthetic | BOOLEAN | NN |
| data_source | TEXT | NN |

Derived attribute: area_m2

### T02 – Transport_Stop

| Attribute | Data Type | Constraint |
|---|---|---|
| stop_id | BIGINT | PK |
| neighborhood_id | BIGINT | FK, NN |
| stop_name | VARCHAR(150) | |
| transport_type | VARCHAR(30) | NN |
| capacity_category | VARCHAR(20) | NN, CK |
| operational_status | VARCHAR(20) | NN |
| geom | GEOMETRY(Point,32636) | NN |
| is_synthetic | BOOLEAN | NN |
| data_source | TEXT | NN |

Foreign key:

neighborhood_id references Neighborhood.

### T03 – Transport_Route

| Attribute | Data Type | Constraint |
|---|---|---|
| route_id | BIGINT | PK |
| route_code | VARCHAR(30) | NN |
| route_name | VARCHAR(150) | |
| transport_type | VARCHAR(30) | NN |
| operational_status | VARCHAR(20) | NN |
| geom | GEOMETRY(MultiLineString,32636) | NN |
| is_synthetic | BOOLEAN | NN |
| data_source | TEXT | NN |

Derived attribute: route_length_m

Each route record represents a specific
ordered route direction or service pattern.

### T04 – Residential_Building

| Attribute | Data Type | Constraint |
|---|---|---|
| building_id | BIGINT | PK |
| neighborhood_id | BIGINT | FK, NN |
| building_type | VARCHAR(50) | NN |
| geom | GEOMETRY(MultiPolygon,32636) | NN |
| is_synthetic | BOOLEAN | NN |
| data_source | TEXT | NN |

Foreign key:

neighborhood_id references Neighborhood.

Derived attribute: footprint_area_m2

### T05 – Pedestrian_Node

| Attribute | Data Type | Constraint |
|---|---|---|
| node_id | BIGINT | PK |
| geom | GEOMETRY(Point,32636) | NN |
| is_synthetic | BOOLEAN | NN |
| data_source | TEXT | NN |

### T06 – Pedestrian_Segment

| Attribute | Data Type | Constraint |
|---|---|---|
| segment_id | BIGINT | PK |
| start_node_id | BIGINT | FK, NN |
| end_node_id | BIGINT | FK, NN |
| road_type | VARCHAR(50) | |
| walkable | BOOLEAN | NN |
| geom | GEOMETRY(LineString,32636) | NN |
| is_synthetic | BOOLEAN | NN |
| data_source | TEXT | NN |

Foreign keys:

- start_node_id references Pedestrian_Node.
- end_node_id references Pedestrian_Node.

Derived attribute: length_m

### T07 – Population_Cell

| Attribute | Data Type | Constraint |
|---|---|---|
| cell_id | BIGINT | PK |
| population_estimate | DOUBLE PRECISION | NN, CK |
| reference_year | SMALLINT | NN, CK |
| geom | GEOMETRY(Polygon,32636) | NN |
| is_synthetic | BOOLEAN | NN |
| data_source | TEXT | NN |

Derived attribute: population_density

### T08 – Accessibility_Assessment

| Attribute | Data Type | Constraint |
|---|---|---|
| assessment_id | BIGINT | PK |
| neighborhood_id | BIGINT | FK, NN |
| assessment_date | DATE | NN |
| scenario_name | VARCHAR(100) | NN |
| analysis_method | VARCHAR(50) | NN |
| low_capacity_threshold_m | INTEGER | NN, CK |
| high_capacity_threshold_m | INTEGER | NN, CK |
| accessible_population | DOUBLE PRECISION | NN, CK |
| total_population | DOUBLE PRECISION | NN, CK |
| is_synthetic | BOOLEAN | NN |
| data_source | TEXT | NN |

Foreign key:

neighborhood_id references Neighborhood.

Derived attribute: accessibility_percentage

### T09 – Route_Stop

| Attribute | Data Type | Constraint |
|---|---|---|
| route_id | BIGINT | PK component, FK |
| stop_sequence | INTEGER | PK component, CK |
| stop_id | BIGINT | FK, NN |
| is_synthetic | BOOLEAN | NN |
| data_source | TEXT | NN |

Composite primary key:

(route_id, stop_sequence)

Foreign keys:

- route_id references Transport_Route.
- stop_id references Transport_Stop.

The composite primary key uniquely identifies
each ordered stop occurrence within a route.

The same stop may occur more than once within
a route at different sequence positions.

## 4. Relationship Mapping

| Conceptual Relationship | Relational Implementation |
|---|---|
| Has Occurrence | Route_Stop.route_id |
| References | Route_Stop.stop_id |
| Contains Stop | Transport_Stop.neighborhood_id |
| Contains Building | Residential_Building.neighborhood_id |
| Intersects | Dynamic PostGIS spatial operation |
| Starts At | Pedestrian_Segment.start_node_id |
| Ends At | Pedestrian_Segment.end_node_id |
| Has Assessment | Accessibility_Assessment.neighborhood_id |

The spatial relationship between neighborhoods
and population cells is calculated dynamically
rather than stored in a permanent junction table.

## 5. Derived Attributes

| Attribute | Calculation |
|---|---|
| area_m2 | ST_Area(geom) |
| route_length_m | ST_Length(geom) |
| footprint_area_m2 | ST_Area(geom) |
| length_m | ST_Length(geom) |
| population_density | population_estimate / (ST_Area(geom) / 1000000.0) |
| accessibility_percentage | 100.0 * accessible_population / NULLIF(total_population, 0) |

Derived attributes may be exposed through
SQL views or calculated during queries.

This approach reduces unnecessary data
duplication and inconsistency.

## 6. Integrity Constraints

The relational database shall enforce:

- Unique and non-null primary keys.
- Valid foreign key references.
- Positive stop sequence values.
- Non-negative population estimates.
- Positive walking-distance thresholds.
- Positive pedestrian segment lengths.
- Valid spatial geometries.
- Consistent spatial reference systems.
- Accessible population not exceeding
  total population.
- Consistency between network segment
  endpoints and associated nodes.
- Clear separation of synthetic and
  real-world analytical datasets.

Cross-table spatial integrity rules will
be validated using appropriate SQL queries
or database triggers where necessary.

## 7. Normalization

The database is designed to minimize
redundancy and update anomalies.

First Normal Form (1NF):

Attributes contain atomic values, and each
record is uniquely identifiable.

Second Normal Form (2NF):

Non-key attributes are intended to depend
on the complete primary key.

The Route_Stop table uses a composite key
to identify ordered stop occurrences.

Third Normal Form (3NF):

Descriptive information is separated into
appropriate entity tables to minimize
transitive dependencies.

Neighborhood information is stored separately
from stops, buildings, and assessment records.

Transport stop information is not duplicated
within the Route_Stop table.

Formal normalization will be reviewed
against the final functional dependencies
during database implementation.

## 8. Spatial Indexing Strategy

GiST spatial indexes are planned for the
geometry columns of the seven spatial tables.

B-tree indexes are planned for frequently
queried foreign keys and descriptive attributes.

The indexing strategy aims to improve
spatial intersection, containment,
distance, and relational queries.

## 9. Spatial Reference System

The preliminary projected coordinate
reference system is:

WGS 84 / UTM Zone 36N
EPSG:32636

The coordinate reference system will be
confirmed after the study area and source
datasets are finalized.

## 10. Database Implementation Plan

| Table | Minimum Synthetic Records |
|---|---:|
| Neighborhood | 200 |
| Transport_Stop | 200 |
| Transport_Route | 200 |
| Residential_Building | 200 |
| Pedestrian_Node | 200 |
| Pedestrian_Segment | 200 |
| Population_Cell | 200 |
| Accessibility_Assessment | 200 |
| Route_Stop | 200 |
| Total | 1800 |

Synthetic records will be generated for
database testing and clearly identified.

Additional records may be generated where
necessary to maintain realistic relationships.

Real-world spatial datasets will be
integrated separately.

## 11. Conclusion

The relational schema provides a structured
foundation for the physical implementation
of the proposed system.

The schema supports spatial data management,
transportation infrastructure queries,
pedestrian network analysis, population
accessibility estimation, and neighborhood-level
decision support.
