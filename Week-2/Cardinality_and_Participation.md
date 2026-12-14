
# Cardinality and Participation Constraints

## 1. Introduction

This document defines the relationship sets,
cardinality ratios, participation constraints,
and structural rules of the conceptual
Entity-Relationship model.

The model consists of eight main entity sets
and seven fundamental relationship sets.

The relationship definitions are based on the
mini-world, business rules, and detailed
system requirements.

## 2. Cardinality and Participation Notation

The conceptual model uses the following
cardinality ratios:

- 1:1 — One-to-one
- 1:N — One-to-many
- N:1 — Many-to-one
- M:N — Many-to-many

Participation constraints are expressed using
minimum and maximum participation values:

- (0,1): Optional participation, at most one.
- (1,1): Mandatory participation, exactly one.
- (0,N): Optional participation, potentially many.
- (1,N): Mandatory participation, one or more.

Total participation is represented by double
lines, while partial participation is
represented by single lines.

## 3. Relationship Definitions

### R01 – Serves

Participating entities:

- Transport Route
- Transport Stop

Cardinality: M:N

Participation:

- Transport Route: (0,N), Partial
- Transport Stop: (0,N), Partial

A transport route may serve multiple transport
stops, and a transport stop may be served by
multiple transport routes.

Partial participation allows incomplete route
information and stops that are not currently
associated with an imported route.

The ordered route-stop occurrences include
a stop_sequence attribute.

The relationship will be implemented through
the Route_Stop associative table.

### R02 – Contains_Stop

Participating entities:

- Neighborhood
- Transport Stop

Cardinality: 1:N

Participation:

- Neighborhood: (0,N), Partial
- Transport Stop: (1,1), Total

A neighborhood may contain zero or multiple
transport stops.

Every transport stop included in the final
study area must be assigned to exactly one
neighborhood.

This relationship will be implemented using
neighborhood_id as a foreign key in the
Transport_Stop table.

### R03 – Contains_Building

Participating entities:

- Neighborhood
- Residential Building

Cardinality: 1:N

Participation:

- Neighborhood: (0,N), Partial
- Residential Building: (1,1), Total

A neighborhood may contain zero or multiple
residential buildings.

Every residential building must be assigned
to exactly one neighborhood based on its
representative location.

This relationship will be implemented using
neighborhood_id as a foreign key in the
Residential_Building table.

### R04 – Intersects

Participating entities:

- Neighborhood
- Population Cell

Cardinality: M:N

Participation:

- Neighborhood: (0,N), Partial
- Population Cell: (0,N), Partial

A neighborhood may spatially intersect
multiple population cells.

A population cell may spatially intersect
multiple neighborhoods.

This relationship is derived from spatial
geometry rather than stored as a permanent
associative table.

PostGIS spatial operations will be used to
identify intersections and allocate population
estimates according to a documented method.

Only intersections with positive overlapping
area will contribute to population allocation.

### R05 – Starts_At

Participating entities:

- Pedestrian Segment
- Pedestrian Node

Cardinality: N:1

Participation:

- Pedestrian Segment: (1,1), Total
- Pedestrian Node: (0,N), Partial

Every pedestrian segment must have exactly
one starting node.

A pedestrian node may act as the starting
node of zero or multiple pedestrian segments.

This relationship will be implemented using
start_node_id as a foreign key in the
Pedestrian_Segment table.

### R06 – Ends_At

Participating entities:

- Pedestrian Segment
- Pedestrian Node

Cardinality: N:1

Participation:

- Pedestrian Segment: (1,1), Total
- Pedestrian Node: (0,N), Partial

Every pedestrian segment must have exactly
one ending node.

A pedestrian node may act as the ending
node of zero or multiple pedestrian segments.

This relationship will be implemented using
end_node_id as a foreign key in the
Pedestrian_Segment table.

The Starts_At and Ends_At relationships
define network topology and support
walking-distance calculations.

The start and end roles do not necessarily
indicate one-way pedestrian movement.

### R07 – Has_Assessment

Participating entities:

- Neighborhood
- Accessibility Assessment

Cardinality: 1:N

Participation:

- Neighborhood: (0,N), Partial
- Accessibility Assessment: (1,1), Total

A neighborhood may have zero or multiple
accessibility assessments.

Every accessibility assessment must belong
to exactly one neighborhood.

Multiple assessments allow the comparison
of different dates, analytical methods,
distance thresholds, and scenarios.

This relationship will be implemented using
neighborhood_id as a foreign key in the
Accessibility_Assessment table.

## 4. Relationship Summary

| ID | Relationship | Entity A | A (Min,Max) | Entity B | B (Min,Max) | Ratio |
|---|---|---|---|---|---|---|
| R01 | Serves | Transport Route | (0,N) | Transport Stop | (0,N) | M:N |
| R02 | Contains_Stop | Neighborhood | (0,N) | Transport Stop | (1,1) | 1:N |
| R03 | Contains_Building | Neighborhood | (0,N) | Residential Building | (1,1) | 1:N |
| R04 | Intersects | Neighborhood | (0,N) | Population Cell | (0,N) | M:N |
| R05 | Starts_At | Pedestrian Segment | (1,1) | Pedestrian Node | (0,N) | N:1 |
| R06 | Ends_At | Pedestrian Segment | (1,1) | Pedestrian Node | (0,N) | N:1 |
| R07 | Has_Assessment | Neighborhood | (0,N) | Accessibility Assessment | (1,1) | 1:N |

## 5. Participation Summary

| Entity | Relationship | Participation |
|---|---|---|
| Transport Route | Serves | Partial |
| Transport Stop | Serves | Partial |
| Neighborhood | Contains_Stop | Partial |
| Transport Stop | Contains_Stop | Total |
| Neighborhood | Contains_Building | Partial |
| Residential Building | Contains_Building | Total |
| Neighborhood | Intersects | Partial |
| Population Cell | Intersects | Partial |
| Pedestrian Segment | Starts_At | Total |
| Pedestrian Node | Starts_At | Partial |
| Pedestrian Segment | Ends_At | Total |
| Pedestrian Node | Ends_At | Partial |
| Neighborhood | Has_Assessment | Partial |
| Accessibility Assessment | Has_Assessment | Total |

## 6. Relationship Implementation

| Relationship | Implementation Method |
|---|---|
| Serves | Route_Stop associative table |
| Contains_Stop | Foreign key in Transport_Stop |
| Contains_Building | Foreign key in Residential_Building |
| Intersects | Derived spatial relationship using PostGIS |
| Starts_At | Foreign key in Pedestrian_Segment |
| Ends_At | Foreign key in Pedestrian_Segment |
| Has_Assessment | Foreign key in Accessibility_Assessment |

The Intersects relationship does not require
an additional permanent relational table.

The preliminary relational model therefore
contains nine tables.

## 7. Structural and Integrity Constraints

- All entity identifiers must be unique.
- Mandatory foreign keys must not be null.
- Foreign keys must reference existing records.
- Each route-stop sequence position must be
  unique within its associated route.
- Every pedestrian segment must reference
  valid starting and ending nodes.
- Network node locations must correspond to
  the associated segment endpoints.
- Neighborhood assignments must be spatially
  consistent with the relevant geometries.
- Population allocation must prevent
  double counting.
- Accessibility assessments must reference
  valid neighborhoods.
- Artificial and real-world records must not
  be unintentionally combined in assessments.

## 8. Derived Spatial Relationships

Additional spatial relationships may be
calculated during database queries and
accessibility analysis.

Examples include:

- Residential buildings accessible from
  public transport stops.
- Population cells within accessibility areas.
- Transport stops connected to the pedestrian
  network.
- Residential locations connected to the
  pedestrian network.
- Neighborhoods with insufficient public
  transportation accessibility.

These analytical relationships are not stored
as independent permanent relationship tables.

Their results depend on the input datasets,
network connectivity, walking-distance
thresholds, and selected analysis scenario.

## 9. Conceptual ER Diagram

The conceptual ER diagram will represent:

- Eight main entity sets.
- Seven fundamental relationship sets.
- Primary key attributes.
- Simple and spatial attributes.
- Derived attributes.
- Cardinality ratios.
- Minimum and maximum participation constraints.
- Total and partial participation.

The diagram will follow the Chen notation
introduced in the course materials.

## 10. Reference

Anbaroglu, B. Entity-Relationship (ER) Model.
Geospatial Data Management (GMT 351).
Hacettepe University, Department of Geomatics
Engineering. Course lecture materials.
