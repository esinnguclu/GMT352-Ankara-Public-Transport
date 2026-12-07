
# Requirements – I

## 1. System Purpose

The proposed GIS-based system aims to manage
public transportation data, assess spatial
accessibility, and support sustainable
transportation planning in Ankara, Türkiye.

The system will contribute to the estimation
of SDG Indicator 11.2.1.

## 2. Functional Requirements

- FR01: The system shall allow authorized users
  to add, update, and delete public transport stops.

- FR02: The system shall manage public transport
  routes and their relationships with transport stops.

- FR03: The system shall store and manage spatial
  and non-spatial datasets.

- FR04: The system shall allow users to search
  public transport stops based on their locations
  and transportation types.

- FR05: The system shall assess public transport
  accessibility using walking distance thresholds
  of 500 meters and 1,000 meters.

- FR06: The system shall identify areas with
  insufficient public transport accessibility.

- FR07: The system shall support the estimation
  of SDG Indicator 11.2.1 using population data.

- FR08: The system shall support the visualization
  of spatial data and accessibility results.

- FR09: The system should support the evaluation
  of proposed new public transport stops.

## 3. Non-functional Requirements

- NFR01 – Data Integrity:
  Primary keys, foreign keys, and database constraints
  shall ensure data consistency.

- NFR02 – Accuracy:
  Spatial data quality, coordinate reference systems,
  and analytical assumptions shall be considered.

- NFR03 – Performance:
  Spatial indexes shall be used where appropriate
  to improve spatial query performance.

- NFR04 – Usability:
  The database structure and queries shall be
  understandable and clearly documented.

- NFR05 – Security:
  Database credentials and restricted information
  shall not be publicly shared.

- NFR06 – Interoperability:
  The system shall support common GIS data formats
  and compatible spatial database technologies.

- NFR07 – Maintainability:
  The database shall support future updates
  and integration of additional datasets.

- NFR08 – Reproducibility:
  Data sources, SQL queries, and analytical methods
  shall be documented in the GitHub repository.

## 4. Preliminary Data Requirements

The following datasets are proposed:

- Public transport stops
- Public transport routes
- Residential buildings
- Pedestrian networks
- Population distribution
- Study area boundaries

Both spatial and non-spatial attributes will
be considered during database design.

Real-world datasets and artificial records
will be clearly distinguished.

## 5. Proposed Technologies

- PostgreSQL: Database management
- PostGIS: Spatial database operations
- QGIS: Spatial data preparation and visualization
- Python: Artificial data generation
- Draw.io: System design diagrams
- GitHub: Documentation and version control

## 6. System Constraints

- The project focuses on spatial accessibility.
- Real-time vehicle tracking is excluded.
- Ticketing and payment systems are excluded.
- Data availability may limit the analysis.
- Artificial data will be used for database testing.
- The final study area will be defined according
  to data availability and project feasibility.

Detailed system requirements, entity relationships,
and design diagrams will be developed in Week 2.
