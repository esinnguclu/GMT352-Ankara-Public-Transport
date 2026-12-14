
# GIS-Based Public Transportation Accessibility and Management System in Ankara, Türkiye

![SDG](https://img.shields.io/badge/SDG-11.2.1-E99B26)
![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791)
![PostGIS](https://img.shields.io/badge/Spatial-PostGIS-4178A4)
![QGIS](https://img.shields.io/badge/GIS-QGIS-589632)
![Status](https://img.shields.io/badge/Status-System%20Design%20Completed-success)

## 1. Project Information

| Information | Details |
|---|---|
| University | Hacettepe University |
| Department | Geomatics Engineering |
| Course | GMT 352 – Geographical Information Systems |
| Instructor | Dr. Berk Anbaroğlu |
| Student | Özgür Esin Güçlü |
| Academic Year | 2026–2027 |
| Study Area | Ankara, Türkiye |
| Sustainable Development Goal | SDG 11 – Sustainable Cities and Communities |
| Target Indicator | SDG 11.2.1 |

## 2. Project Overview

Public transportation accessibility is an important
component of sustainable urban development, social
inclusion, and effective transportation planning.

This project aims to design and develop a GIS-based
system to assess public transportation accessibility
within a selected urban study area of Ankara, Türkiye.

The proposed system integrates public transportation
stops, transportation routes, residential buildings,
administrative boundaries, pedestrian networks,
and population distribution within a spatial
database framework.

The system is designed to support transportation
infrastructure management, network-based accessibility
analysis, population coverage estimation, and the
identification of potentially underserved areas.

The project combines conceptual database modeling,
UML-based system design, spatial database implementation,
and geospatial decision-support analysis.

## 3. Sustainable Development Goal

### SDG 11 – Sustainable Cities and Communities

**Target 11.2:** Provide access to safe, affordable,
accessible, and sustainable transport systems for all.

**Indicator 11.2.1:** Proportion of population that
has convenient access to public transport.

Official indicator information:

- [United Nations – Sustainable Development Goal 11](https://sdgs.un.org/goals/goal11)
- [United Nations – SDG Indicator Metadata](https://unstats.un.org/sdgs/metadata/)

### Accessibility Criteria

| Transportation Category | Default Walking Distance |
|---|---:|
| Low-capacity public transportation | 500 m |
| High-capacity public transportation | 1000 m |

Accessibility shall be evaluated using pedestrian
network distances where suitable network data
are available.

Overlapping accessibility areas shall be combined
to prevent population double counting.

The estimated accessibility percentage is calculated as:

**Accessibility (%) = (Accessible Population / Total Population) × 100**

The percentage is undefined when the total
population equals zero.

The resulting accessibility estimate is related
to SDG Indicator 11.2.1 but is not presented as
an official indicator value.

## 4. Project Objectives

The main objectives of the project are:

- Design a consistent spatial database for public
  transportation infrastructure.
- Model transportation, residential, administrative,
  population, and pedestrian network entities.
- Define system requirements and stakeholder needs.
- Develop conceptual ER and UML system models.
- Implement a PostgreSQL/PostGIS spatial database.
- Evaluate pedestrian access to public transportation.
- Estimate neighborhood-level population accessibility.
- Identify potentially underserved residential areas.
- Support spatial queries and transportation planning.
- Establish a transparent and reproducible analytical
  workflow.

## 5. Proposed Technologies

| Technology | Intended Purpose |
|---|---|
| PostgreSQL | Relational database management |
| PostGIS | Spatial data storage and spatial operations |
| QGIS | Spatial visualization and geospatial analysis |
| SQL | Database implementation and queries |
| Python | Data processing and analytical automation |
| Draw.io | Conceptual ER and UML modeling |
| GitHub | Version control and project documentation |
| OpenStreetMap | Potential transportation and pedestrian network data source |

The preliminary projected coordinate reference
system is WGS 84 / UTM Zone 36N (EPSG:32636).

The final coordinate reference system and input
datasets shall be confirmed during implementation.

## 6. Project Schedule and Progress

| Phase | Deadline | Main Deliverables | Status |
|---|---|---|---|
| Week 1 | December 8, 2026 | Problem definition, SDG investigation, legal and ethical aspects, initial requirements, literature investigation | Completed |
| Week 2 | December 15, 2026 | Mini-world, detailed requirements, actors, ER model, UML diagrams, relational schema | Completed |
| Week 3 | December 22, 2026 | Database implementation, synthetic data, real-world data integration, SQL queries | Planned |
| Final Submission | December 27, 2026 | Final project report and integrated project documentation | Planned |

## 7. Repository Organization

### Week 1 – Problem Definition and Initial Requirements

[Open Week 1 Documentation](Week-1/)

The first phase establishes the project motivation,
sustainable development context, preliminary
requirements, legal and ethical considerations,
and academic literature foundation.

Completed activities:

- [x] Problem definition
- [x] SDG investigation
- [x] Legal and ethical considerations
- [x] Preliminary system requirements
- [x] Academic literature investigation

### Week 2 – Requirements and System Design

[Open Week 2 Documentation](Week-2/)

The second phase establishes the conceptual,
functional, static, dynamic, and logical design
of the proposed system.

| Document | Description |
|---|---|
| [Mini-world Definition](Week-2/Mini_World_Definition.md) | System environment, scope, entities, and business rules |
| [Actors and Stakeholders](Week-2/Actors_and_Stakeholders.md) | System actors, responsibilities, and stakeholder needs |
| [Requirements II](Week-2/Requirements_II.md) | Detailed functional and non-functional requirements |
| [Entities and Attributes](Week-2/Entities_and_Attributes.md) | Entity definitions, identifiers, attributes, and data domains |
| [Cardinality and Participation](Week-2/Cardinality_and_Participation.md) | Relationship definitions and structural constraints |
| [Relational Schema](Week-2/Relational_Schema.md) | Logical database structure and integrity constraints |
| [System Design Diagrams](Week-2/Diagrams/README.md) | Conceptual ER and UML diagram documentation |

Completed activities:

- [x] Mini-world definition
- [x] Actor and stakeholder identification
- [x] Detailed functional requirements
- [x] Detailed non-functional requirements
- [x] Entity and attribute definitions
- [x] Cardinality and participation constraints
- [x] Conceptual ER diagram
- [x] UML use-case diagram
- [x] UML class diagram
- [x] UML sequence diagram
- [x] Logical relational schema

### Week 3 – Database Implementation and Spatial Queries

The third phase will transform the conceptual
and logical design into a functional spatial
database implementation.

Planned activities:

- [ ] PostgreSQL database creation
- [ ] PostGIS extension configuration
- [ ] Relational table implementation
- [ ] Primary and foreign key constraints
- [ ] Spatial and domain integrity constraints
- [ ] Spatial index creation
- [ ] Synthetic data generation
- [ ] Minimum 200 artificial records per table
- [ ] Minimum 1800 artificial records in total
- [ ] Real-world dataset integration
- [ ] Minimum five SQL queries
- [ ] Spatial visualization in QGIS
- [ ] Initial analytical findings
- [ ] Database and analytical validation

### Final Submission

Planned activities:

- [ ] Final database validation
- [ ] Accessibility analysis and interpretation
- [ ] Final maps and figures
- [ ] Discussion of methodological limitations
- [ ] Academic project report
- [ ] Final repository organization

## 8. System Design

The final conceptual design contains eight
strong entities, one weak entity, and eight
relationships.

The Route Stop weak entity preserves ordered
transport stop occurrences within transport routes.

Its composite relational primary key consists of:

(route_id, stop_sequence)

The proposed system is documented through
one conceptual ER diagram and three complementary
UML diagrams.

### 8.1. Conceptual Entity-Relationship Diagram

![Conceptual ER Diagram](Week-2/Diagrams/ER_Diagram.png)

**Figure 1.** Conceptual Entity-Relationship model
representing the entities, attributes, relationships,
cardinalities, and participation constraints of
the proposed system.

[Vector version](Week-2/Diagrams/ER_Diagram.svg) |
[Editable source](Week-2/Diagrams/ER_Diagram.drawio)

### 8.2. UML Use-case Diagram

![UML Use-case Diagram](Week-2/Diagrams/Use_Case_Diagram.png)

**Figure 2.** UML use-case diagram illustrating
system actors and functional interactions.

[Vector version](Week-2/Diagrams/Use_Case_Diagram.svg) |
[Editable source](Week-2/Diagrams/Use_Case_Diagram.drawio)

### 8.3. UML Class Diagram

![UML Class Diagram](Week-2/Diagrams/Class_Diagram.png)

**Figure 3.** UML class diagram representing
data classes, attributes, operations, structural
associations, and analytical service functionality.

[Vector version](Week-2/Diagrams/Class_Diagram.svg) |
[Editable source](Week-2/Diagrams/Class_Diagram.drawio)

### 8.4. UML Sequence Diagram

![UML Sequence Diagram](Week-2/Diagrams/Sequence_Diagram.png)

**Figure 4.** UML sequence diagram illustrating
the accessibility assessment workflow, system
interactions, data validation, and alternative
execution scenarios.

[Vector version](Week-2/Diagrams/Sequence_Diagram.svg) |
[Editable source](Week-2/Diagrams/Sequence_Diagram.drawio)

## 9. Proposed Database Structure

| Table | Primary Key | Geometry |
|---|---|---|
| Transport_Stop | stop_id | Point |
| Transport_Route | route_id | MultiLineString |
| Neighborhood | neighborhood_id | MultiPolygon |
| Residential_Building | building_id | MultiPolygon |
| Pedestrian_Segment | segment_id | LineString |
| Population_Cell | cell_id | Polygon |
| Pedestrian_Node | node_id | Point |
| Accessibility_Assessment | assessment_id | Non-spatial |
| Route_Stop | route_id, stop_sequence | Non-spatial |

The database design includes primary keys,
foreign keys, domain constraints, spatial
integrity rules, and data provenance attributes.

Derived spatial relationships shall be evaluated
using PostGIS spatial operations where appropriate.

The AccessibilityService class represents
analytical software functionality and does
not constitute an additional database table.

## 10. Proposed Analytical Workflow

The planned accessibility assessment workflow
consists of the following stages:

1. Acquire transportation, residential,
   administrative, pedestrian network, and
   population datasets.
2. Validate and harmonize spatial datasets.
3. Transform datasets into a suitable
   projected coordinate reference system.
4. Import datasets into PostgreSQL/PostGIS.
5. Validate database integrity and network
   connectivity.
6. Classify public transportation stops
   according to capacity categories.
7. Calculate pedestrian network accessibility
   using the adopted distance thresholds.
8. Combine overlapping accessibility areas.
9. Estimate accessible and total population.
10. Calculate neighborhood-level accessibility
    percentages.
11. Store valid accessibility assessment results.
12. Visualize and interpret spatial results in QGIS.

This workflow represents the planned implementation
strategy and has not yet been fully executed.

## 11. System Design Statistics

| Component | Quantity |
|---|---:|
| Strong entities | 8 |
| Weak entities | 1 |
| Total conceptual entities | 9 |
| Conceptual relationships | 8 |
| Identifying relationships | 1 |
| Spatial entities | 7 |
| Non-spatial entities | 2 |
| Proposed relational tables | 9 |
| Functional requirements | 13 |
| Non-functional requirements | 10 |
| Business rules | 18 |
| Acceptance criteria | 14 |
| System actors | 4 |
| UML diagrams | 3 |
| UML use cases | 15 |
| UML classes | 10 |
| Sequence diagram participants | 5 |
| Minimum planned artificial records | 1800 |
| Minimum planned SQL queries | 5 |

These statistics describe the completed system
design and planned implementation requirements.

## 12. Academic Literature Foundation

The project is supported by academic literature
on public transportation accessibility and
open-data-based SDG assessment.

Nieland et al. (2025). Introducing PtAC – an
open source tool to assess SDG 11.2 using open data.
Transportation Research Interdisciplinary Perspectives.

**DOI:** [10.1016/j.trip.2025.101516](https://doi.org/10.1016/j.trip.2025.101516)

The study provides a relevant methodological
foundation for investigating public transportation
accessibility through open geospatial data.

The proposed project develops its own spatial
database structure and analytical workflow.

## 13. Legal and Ethical Considerations

The project uses aggregated population information
rather than individual personal records.

The following principles shall be maintained:

- Respect dataset licensing conditions.
- Document original data sources.
- Avoid collecting personal mobility information.
- Protect database credentials and access information.
- Clearly distinguish synthetic and real-world data.
- Document analytical assumptions and limitations.
- Avoid presenting artificial records as actual
  transportation conditions.
- Avoid presenting estimated accessibility values
  as official SDG statistics.

## 14. Scope and Limitations

The project focuses on spatial public transportation
accessibility and academic decision support.

The following components are outside the project scope:

- Real-time vehicle tracking.
- Ticketing and payment systems.
- Individual passenger monitoring.
- Real-time traffic prediction.
- Mobile navigation services.
- Individual mobility profiling.

Accessibility estimates depend on the availability,
completeness, accuracy, and temporal consistency
of the selected input datasets.

The proposed system does not fully represent
all affordability, service frequency, demographic,
temporal, and individual mobility dimensions
of public transportation accessibility.

The final study area and datasets shall be
confirmed during the implementation phase.

## 15. Expected Outcomes

The project is expected to deliver:

- A documented conceptual and logical database design.
- A functional PostgreSQL/PostGIS spatial database.
- Synthetic and real-world data integration.
- Reproducible spatial and relational queries.
- Public transportation accessibility estimates.
- Neighborhood-level accessibility visualizations.
- Identification of potentially underserved areas.
- An academic final project report.

The proposed system aims to demonstrate the
applicability of geospatial database technologies
to sustainable urban transportation challenges.

---

**Özgür Esin Güçlü**

Hacettepe University | Department of Geomatics Engineering

GMT 352 – Geographical Information Systems | 2026–2027
