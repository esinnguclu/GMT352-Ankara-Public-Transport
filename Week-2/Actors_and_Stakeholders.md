
# Actors and Stakeholders

## 1. Overview

The proposed GIS-Based Public Transportation Accessibility and Management System involves several actors and stakeholders with different responsibilities, requirements, and interests.

Actors directly interact with the system, whereas stakeholders may influence the system or benefit from its outcomes without directly interacting with it.

## 2. System Actors

### 2.1. Database Administrator

Responsibilities:

- Manage the PostgreSQL/PostGIS database.
- Import, update, and maintain datasets.
- Manage user permissions and database security.
- Ensure data integrity and consistency.
- Maintain database backups.

### 2.2. GIS Analyst

Responsibilities:

- Prepare and validate spatial datasets.
- Perform spatial and network-based analyses.
- Calculate walking distances to transport stops.
- Estimate accessible population.
- Calculate accessibility percentages.
- Generate thematic maps.
- Record accessibility assessment results.

### 2.3. Transportation Planner

Responsibilities:

- Examine public transportation infrastructure.
- Identify underserved neighborhoods.
- Compare accessibility assessment results.
- Evaluate potential transport stop locations.
- Support sustainable transportation planning.
- Prioritize areas for potential infrastructure improvements.

### 2.4. Authorized Viewer

Responsibilities:

- Search and view public transport information.
- Examine accessibility maps.
- Review existing assessment results.
- Compare neighborhood-level accessibility indicators.

The authorized viewer has read-only access and cannot modify database records.

## 3. Stakeholders

| Stakeholder | Interest in the System |
|---|---|
| Ankara Metropolitan Municipality | Sustainable urban development and transportation planning |
| EGO General Directorate | Public transportation infrastructure and service accessibility |
| District Municipalities | Neighborhood-level accessibility and local infrastructure improvements |
| Urban and Transportation Planners | Evidence-based spatial decision-making |
| GIS Professionals and Researchers | Spatial data analysis and reproducible methodologies |
| Residents and Public Transport Users | Improved access to public transportation |
| Elderly People and People with Disabilities | Inclusive and accessible transportation services |
| Academic Institutions | Research, education, and sustainable urban development |

## 4. Actor Permissions

| System Operation | Database Administrator | GIS Analyst | Transportation Planner | Authorized Viewer |
|---|---|---|---|---|
| Manage database structure | Yes | No | No | No |
| Manage user permissions | Yes | No | No | No |
| Import and update datasets | Yes | Yes | No | No |
| Search transportation data | Yes | Yes | Yes | Yes |
| Perform accessibility analysis | No | Yes | No | No |
| Record assessment results | No | Yes | No | No |
| View accessibility results | Yes | Yes | Yes | Yes |
| Compare assessment results | Yes | Yes | Yes | Yes |
| Evaluate proposed stop scenarios | No | Yes | Yes | No |

## 5. Stakeholder Needs

The main stakeholder needs include:

- Reliable and up-to-date transportation data.
- Accurate spatial accessibility assessments.
- Identification of underserved residential areas.
- Transparent and reproducible analytical methods.
- Accessible and understandable map-based results.
- Support for sustainable and inclusive transportation planning.
- Protection of privacy and responsible data management.

## 6. Relationship with System Design

The identified actors will provide the foundation for the UML Use-case Diagram.

Actor responsibilities and permissions will also guide the functional requirements, database access rules, and system interaction scenarios.

Stakeholder needs will be considered throughout the conceptual, logical, and physical database design stages.

The identified institutions are potential stakeholders. Their inclusion does not imply formal participation, endorsement, or institutional collaboration in this academic project.
