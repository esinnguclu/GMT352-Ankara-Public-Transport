
# System Design Diagrams

## GIS-Based Public Transportation Accessibility
## and Management System in Ankara, Türkiye

**Course:** GMT352  
**Project Phase:** Week 2 – Conceptual and Logical System Design  
**Related Sustainable Development Goal:** SDG 11.2.1

---

## 1. Design Overview

This directory presents the conceptual database model
and Unified Modeling Language (UML) diagrams developed
for the proposed public transportation accessibility
and management system.

The diagrams describe the database structure,
system functionality, software architecture,
and accessibility analysis workflow.

## 2. Entity-Relationship Diagram

The conceptual ER model follows Chen notation and
represents eight main entities and one dependent
route-stop occurrence entity.

The model defines entity attributes, primary keys,
derived attributes, relationships, cardinalities,
and participation constraints.

![Entity-Relationship Diagram](ER_Diagram.png)

**Figure 1.** Conceptual Entity-Relationship model
of the proposed spatial transportation database.

[Editable source](ER_Diagram.drawio) |
[Vector version](ER_Diagram.svg)

---

## 3. UML Use-case Diagram

The use-case diagram describes the functional
requirements of the proposed system and the
interactions between four main actors:

- Database Administrator
- GIS Analyst
- Transportation Planner
- Authorized Viewer

The model represents system functionality,
actor associations, actor generalization,
and mandatory included behavior.

![UML Use-case Diagram](Use_Case_Diagram.png)

**Figure 2.** UML use-case diagram illustrating
system functionality and actor interactions.

[Editable source](Use_Case_Diagram.drawio) |
[Vector version](Use_Case_Diagram.svg)

---

## 4. UML Class Diagram

The class diagram presents the proposed static
software structure, including nine data classes
and one accessibility analysis service class.

It describes attributes, data types, operations,
visibility, associations, multiplicities,
and dependency relationships.

The AccessibilityService class represents
analytical functionality rather than an
additional database table.

![UML Class Diagram](Class_Diagram.png)

**Figure 3.** UML class diagram representing
the proposed object-oriented system structure.

[Editable source](Class_Diagram.drawio) |
[Vector version](Class_Diagram.svg)

---

## 5. UML Sequence Diagram

The sequence diagram illustrates the proposed
accessibility assessment workflow.

The workflow includes:

- Study area and threshold selection.
- Spatial data retrieval and validation.
- Pedestrian network accessibility analysis.
- Accessible population estimation.
- Accessibility percentage calculation.
- Assessment storage and visualization.

An alternative combined fragment represents
valid and invalid input data scenarios.

![UML Sequence Diagram](Sequence_Diagram.png)

**Figure 4.** UML sequence diagram illustrating
the public transportation accessibility
assessment workflow.

[Editable source](Sequence_Diagram.drawio) |
[Vector version](Sequence_Diagram.svg)

---

## 6. Design Summary

| Design Component | Quantity |
|---|---:|
| Main ER entities | 8 |
| Dependent ER entities | 1 |
| ER relationships | 8 |
| Proposed database tables | 9 |
| UML diagrams | 3 |
| System actors | 4 |
| Use cases | 15 |
| UML classes | 10 |
| Sequence diagram participants | 5 |

## 7. File Formats

Each diagram is provided in three formats:

| Format | Purpose |
|---|---|
| DRAWIO | Editable original diagram |
| PNG | Direct visualization and report integration |
| SVG | Scalable vector representation |

All diagrams were developed using diagrams.net.

## 8. Design Status

The diagrams represent the conceptual and logical
design of the proposed system.

Physical database implementation, real-world data
integration, synthetic data generation, spatial
queries, and analytical validation are planned
for the subsequent project phase.

The proposed accessibility calculation provides
a spatial estimate related to SDG 11.2.1 and
does not constitute an official indicator value.

---

**Project:** Ankara Public Transportation Accessibility  
**Design Phase:** Week 2  
**Institution:** Hacettepe University
