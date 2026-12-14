
# Cardinality and Participation Constraints

## 1. Introduction

This document defines the relationship sets,
cardinality ratios, participation constraints,
and structural integrity rules of the conceptual
Entity-Relationship model.

The final conceptual model consists of eight
strong entity sets, one weak entity set,
and eight relationship sets.

The Route Stop weak entity represents ordered
stop occurrences within transport routes.

The relationship definitions are based on the
mini-world, business rules, detailed system
requirements, and final conceptual ER model.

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

Weak entities are represented by double
rectangles, and identifying relationships
are represented by double diamonds.

The partial key of a weak entity is unique
within its associated owner entity.

## 3. Relationship Definitions

### R01 – Has_Occurrence

Participating entities:

- Transport Route
- Route Stop

Cardinality: 1:N

Participation:

- Transport Route: (0,N), Partial
- Route Stop: (1,1), Total

Relationship type: Identifying relationship.

A transport route may contain zero or multiple
ordered Route Stop occurrences.

Every Route Stop occurrence must belong to
exactly one transport route.

Route Stop is a weak entity whose existence
and identification depend on Transport Route.

The stop_sequence attribute acts as a
partial key within its associated route.

The complete identifier consists of:

(route_id, stop_sequence)

Partial participation on the Transport Route
side allows incomplete route information
during preliminary data integration.

This relationship is implemented using
route_id as a mandatory foreign key and
a component of the composite primary key
in the Route_Stop table.

### R02 – References

Participating entities:

- Transport Stop
- Route Stop

Cardinality: 1:N

Participation:

- Transport Stop: (0,N), Partial
- Route Stop: (1,1), Total

A transport stop may be referenced by zero
or multiple Route Stop occurrences.

Every Route Stop occurrence must reference
exactly one transport stop.

This relationship allows the same physical
transport stop to appear in multiple routes
or more than once within the same route.

This relationship is implemented using
stop_id as a mandatory foreign key in
the Route_Stop table.

Together, Has_Occurrence and References
resolve the many-to-many association between
transport routes and transport stops while
preserving the ordered sequence of stops.

### R03 – Contains_Stop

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

Neighborhood assignments shall be spatially
consistent with the stop locations.

This relationship is implemented using
neighborhood_id as a mandatory foreign key
in the Transport_Stop table.

### R04 – Contains_Building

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

A consistent assignment method shall be
applied to buildings located near or across
neighborhood boundaries.

This relationship is implemented using
neighborhood_id as a mandatory foreign key
in the Residential_Building table.

### R05 – Intersects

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

Population estimates must not be counted
multiple times when population cells intersect
different accessibility areas.

### R06 – Starts_At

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

This relationship is implemented using
start_node_id as a mandatory foreign key
in the Pedestrian_Segment table.

The starting node geometry must correspond
to the starting endpoint of the segment.

### R07 – Ends_At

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

This relationship is implemented using
end_node_id as a mandatory foreign key
in the Pedestrian_Segment table.

The ending node geometry must correspond
to the ending endpoint of the segment.

The Starts_At and Ends_At relationships
define network topology and support
walking-distance calculations.

The start and end roles do not necessarily
indicate one-way pedestrian movement.

Pedestrian movement restrictions shall be
considered according to available network
information.

### R08 – Has_Assessment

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

This relationship is implemented using
neighborhood_id as a mandatory foreign key
in the Accessibility_Assessment table.

The accessibility percentage represents
a spatial estimate related to SDG 11.2.1
rather than an official indicator value.

## 4. Relationship Summary

| ID | Relationship | Entity A | A (Min,Max) | Entity B | B (Min,Max) | Ratio |
|---|---|---|---|---|---|---|
| R01 | Has_Occurrence | Transport Route | (0,N) | Route Stop | (1,1) | 1:N |
| R02 | References | Transport Stop | (0,N) | Route Stop | (1,1) | 1:N |
| R03 | Contains_Stop | Neighborhood | (0,N) | Transport Stop | (1,1) | 1:N |
| R04 | Contains_Building | Neighborhood | (0,N) | Residential Building | (1,1) | 1:N |
| R05 | Intersects | Neighborhood | (0,N) | Population Cell | (0,N) | M:N |
| R06 | Starts_At | Pedestrian Segment | (1,1) | Pedestrian Node | (0,N) | N:1 |
| R07 | Ends_At | Pedestrian Segment | (1,1) | Pedestrian Node | (0,N) | N:1 |
| R08 | Has_Assessment | Neighborhood | (0,N) | Accessibility Assessment | (1,1) | 1:N |

## 5. Participation Summary

| Entity | Relationship | Participation |
|---|---|---|
| Transport Route | Has_Occurrence | Partial |
| Route Stop | Has_Occurrence | Total |
| Transport Stop | References | Partial |
| Route Stop | References | Total |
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
| Has_Occurrence | route_id foreign key and primary key component in Route_Stop |
| References | stop_id foreign key in Route_Stop |
| Contains_Stop | neighborhood_id foreign key in Transport_Stop |
| Contains_Building | neighborhood_id foreign key in Residential_Building |
| Intersects | Derived spatial relationship using PostGIS |
| Starts_At | start_node_id foreign key in Pedestrian_Segment |
| Ends_At | end_node_id foreign key in Pedestrian_Segment |
| Has_Assessment | neighborhood_id foreign key in Accessibility_Assessment |

The Route_Stop table implements the dependent
weak entity and preserves the ordered
association between routes and stops.

The Intersects relationship does not require
an additional permanent relational table.

The proposed relational model therefore
contains nine tables.

## 7. Structural and Integrity Constraints

The following integrity constraints shall
be enforced during database implementation.

### 7.1. Entity Integrity

- All primary keys must be unique and non-null.
- Each weak entity must have a valid owner entity.
- The combination of route_id and stop_sequence
  must uniquely identify each Route Stop occurrence.
- Stop sequence values must be positive integers.

### 7.2. Referential Integrity

- Mandatory foreign keys must not be null.
- Foreign keys must reference existing records.
- Each Route Stop occurrence must reference
  a valid transport route and transport stop.
- Every pedestrian segment must reference
  valid starting and ending nodes.
- Accessibility assessments must reference
  valid neighborhoods.

### 7.3. Spatial Integrity

- Spatial geometries must be valid.
- Geometry types must match their entity definitions.
- Spatial datasets must use a consistent CRS
  during spatial analysis.
- Network node locations must correspond to
  the associated segment endpoints.
- Neighborhood assignments must be spatially
  consistent with the relevant geometries.
- Pedestrian network connectivity must be
  evaluated before accessibility analysis.

### 7.4. Analytical Integrity

- Population estimates must be non-negative.
- Accessible population must not exceed
  the corresponding total population.
- Walking-distance thresholds must be positive.
- Population allocation must prevent
  double counting.
- Accessibility percentages must be between
  zero and 100 when total population is positive.
- Accessibility percentage is undefined
  when total population equals zero.
- Invalid or incomplete analytical results
  must not be stored as successful assessments.

### 7.5. Data Provenance

- Artificial and real-world records must
  be clearly distinguishable.
- Data sources must be documented.
- Artificial and real-world records must not
  be unintentionally combined in assessments.
- Synthetic data shall be used for database
  testing rather than real-world policy conclusions.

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

The default accessibility thresholds are:

- 500 meters for low-capacity public transport.
- 1000 meters for high-capacity public transport.

Walking accessibility shall be evaluated
using pedestrian network distances rather
than straight-line distances where suitable
network data are available.

Overlapping accessibility areas shall be
combined before estimating accessible
population to prevent double counting.

## 9. Conceptual ER Diagram

The final conceptual ER diagram represents:

- Eight strong entity sets.
- One dependent weak entity set.
- Eight relationship sets.
- One identifying relationship.
- Primary key attributes.
- One partial key attribute.
- Simple and spatial attributes.
- Derived attributes.
- Cardinality ratios.
- Minimum and maximum participation constraints.
- Total and partial participation.

The conceptual model follows the Chen notation
introduced in the course materials.

![Conceptual ER Diagram](Diagrams/ER_Diagram.png)

**Figure 1.** Conceptual Entity-Relationship
model illustrating entity sets, relationships,
cardinality ratios, and participation
constraints of the proposed system.

[Editable diagram](Diagrams/ER_Diagram.drawio) |
[Vector version](Diagrams/ER_Diagram.svg)

## 10. Final Relationship Statistics

| Component | Quantity |
|---|---:|
| Strong entities | 8 |
| Weak entities | 1 |
| Total entities | 9 |
| Total relationships | 8 |
| One-to-many relationships | 7 |
| Many-to-many relationships | 1 |
| Identifying relationships | 1 |
| Total participation constraints | 7 |
| Partial participation constraints | 9 |
| Foreign key constraints | 7 |
| Proposed relational tables | 9 |

The one-to-many relationship count includes
relationships expressed as N:1 according
to the ordering of participating entities.

The identifying relationship is included
in the total relationship count.

## 11. Consistency with UML Models

The UML Class Diagram represents the same
structural relationships through associations
and multiplicity values.

The following equivalences are used:

| ER Participation | UML Multiplicity |
|---|---|
| (0,1) | 0..1 |
| (1,1) | 1 |
| (0,N) | 0..* |
| (1,N) | 1..* |

The AccessibilityService class represents
analytical software functionality and does
not introduce an additional database entity.

The UML Sequence Diagram illustrates how
spatial relationships and network connectivity
are used during accessibility assessment.

The UML Use-case Diagram represents the
functional interactions between system
actors and the proposed system.

## 12. Related Design Documents

- [Mini-world Definition](Mini_World_Definition.md)
- [Actors and Stakeholders](Actors_and_Stakeholders.md)
- [Requirements II](Requirements_II.md)
- [Entities and Attributes](Entities_and_Attributes.md)
- [Relational Schema](Relational_Schema.md)
- [System Design Diagrams](Diagrams/README.md)
- [UML Class Diagram](Diagrams/Class_Diagram.svg)
- [UML Sequence Diagram](Diagrams/Sequence_Diagram.svg)

## 13. Reference

Anbaroglu, B. Entity-Relationship (ER) Model.
Geospatial Data Management (GMT 351).
Hacettepe University, Department of Geomatics
Engineering. Course lecture materials.
