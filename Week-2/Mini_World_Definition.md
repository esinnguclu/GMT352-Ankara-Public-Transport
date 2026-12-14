
# Mini-world Definition

## 1. Description of the Mini-world

The mini-world represents the public transportation system and its spatial relationships with residential areas, pedestrian networks, and population distribution within the selected urban study area of Ankara, Türkiye.

The proposed GIS-based system aims to integrate transportation infrastructure management, spatial accessibility analysis, and decision support in accordance with Sustainable Development Goal (SDG) Indicator 11.2.1.

## 2. Entity Sets

The mini-world consists of eight main entity sets.

| Entity | Description | Geometry |
|---|---|---|
| Transport Stop | Bus stops, metro stations, and other public transport access points | Point |
| Transport Route | Public transportation routes operating within the study area | LineString |
| Neighborhood | Administrative neighborhood boundaries | Polygon |
| Residential Building | Buildings used for residential purposes | Polygon |
| Pedestrian Segment | Walkable road and pedestrian network segments | LineString |
| Population Cell | Spatial units containing aggregated population estimates | Polygon |
| Pedestrian Node | Connection points of the pedestrian network | Point |
| Accessibility Assessment | Recorded accessibility analysis results | Non-spatial |

Each entity has a unique identifier and relevant descriptive attributes. Spatial entities also contain geometry attributes.

## 3. Relationships and Business Rules

### 3.1. Transportation Infrastructure

- A transport route can serve multiple transport stops.
- A transport stop can be served by multiple transport routes.
- The relationship between transport routes and stops is many-to-many.
- The route-stop relationship includes a stop sequence attribute representing the order of stops along a route.

### 3.2. Administrative and Residential Structure

- A neighborhood may contain multiple transport stops.
- A transport stop is assigned to one neighborhood within the study area.
- A neighborhood may contain multiple residential buildings.
- A residential building is assigned to one neighborhood based on its representative location.
- Population cells may spatially intersect multiple neighborhoods.

### 3.3. Pedestrian Network

- Each pedestrian segment has one starting node and one ending node.
- A pedestrian node may be connected to multiple pedestrian segments.
- Pedestrian segments have measurable lengths used in walking-distance calculations.
- Transport stops and residential locations can be connected to the pedestrian network for accessibility analysis.

### 3.4. Accessibility Assessment

- A neighborhood may have multiple accessibility assessments.
- Each accessibility assessment belongs to one neighborhood.
- Each assessment records its date, analysis method, distance thresholds, estimated accessible population, and total population.
- Accessibility percentages are calculated from population estimates.
- Accessibility relationships between residential locations and transport stops are derived through spatial and network analysis.

## 4. Accessibility Criteria

The system adopts the following walking-distance thresholds based on the SDG 11.2.1 methodology:

- 500 meters for low-capacity public transportation.
- 1,000 meters for high-capacity public transportation.

Walking distances will be calculated using the pedestrian network where suitable network data are available.

Overlapping accessibility areas will be combined to prevent double counting of the population.

The estimated accessibility percentage is calculated as:

Accessibility (%) = (Accessible Population / Total Population) × 100

## 5. Questions Supported by the Database

The database is designed to answer the following questions:

1. Which public transport stops are located within a selected neighborhood?
2. Which transportation routes serve a particular transport stop?
3. What is the ordered sequence of stops along a transport route?
4. Which residential buildings have convenient access to public transportation?
5. Which pedestrian network segments connect residential areas to transport stops?
6. Which neighborhoods have insufficient public transportation accessibility?
7. What proportion of the population has convenient access to public transportation?
8. How do accessibility results vary between neighborhoods?
9. How do accessibility results change under different analysis scenarios?
10. Which areas should be prioritized for potential transportation improvements?

## 6. Preliminary Relational Structure

The eight main entity sets will be represented as relational database tables.

An additional associative table, Route_Stop, will resolve the many-to-many relationship between Transport_Route and Transport_Stop.

The preliminary database structure therefore consists of nine tables:

1. Transport_Stop
2. Transport_Route
3. Neighborhood
4. Residential_Building
5. Pedestrian_Segment
6. Population_Cell
7. Pedestrian_Node
8. Accessibility_Assessment
9. Route_Stop

Primary keys, foreign keys, cardinality constraints, and integrity rules will be defined during the conceptual and logical database design stages.

Spatial relationships that can be derived from geometry will be evaluated using PostGIS spatial operations where appropriate.

## 7. Scope and Limitations

The system focuses on spatial accessibility assessment, transportation infrastructure management, and decision support.

The following components are outside the current project scope:

- Real-time vehicle tracking.
- Ticketing and payment systems.
- Individual passenger travel records.
- Real-time traffic prediction.
- Mobile navigation applications.

The system uses aggregated population data rather than personal information.

The final study area and dataset selection will depend on data availability and project feasibility.

Artificial records generated for database testing will be clearly distinguished from real-world datasets.

The estimated accessibility indicator will not be presented as an official SDG statistic.

## 8. Expected Outcome

The mini-world provides the conceptual foundation for requirements analysis, Entity-Relationship modeling, UML diagrams, relational database implementation, and spatial accessibility queries.

The proposed system is intended to support sustainable and inclusive transportation planning, identify potentially underserved residential areas, and provide a reproducible framework for public transportation accessibility assessment.
