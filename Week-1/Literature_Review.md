
# Literature Review – Scopus Paper

## 1. Selected Article

Title: Introducing PtAC – an open source tool to assess 
SDG 11.2 using open data

Authors: Simon Nieland, Mirko Goletz, Daniel Krajzewicz,
and Daniela Palacios Lopez

Publication Year: 2025

Journal: Transportation Research Interdisciplinary Perspectives

Publisher: Elsevier

DOI: 10.1016/j.trip.2025.101516

Scopus Source:
https://www.scopus.com/sourceid/21100943534

## 2. Research Aim

Nieland et al. (2025) developed an open-source Python 
library called PtAC to calculate SDG Indicator 11.2.1.

The main objective of the study is to provide a transparent,
reproducible, and cost-effective method for measuring
public transport accessibility using open data.

## 3. Methodology

The study uses four main spatial datasets:

- City boundaries
- Public transport stop locations
- Walkable street networks from OpenStreetMap
- Population data from WSF2019-Pop

The shortest walking distances between population points
and public transport stops are calculated using the
street network.

The accessibility thresholds are 500 meters for
low-capacity public transport and 1,000 meters for
high-capacity public transport.

## 4. Main Findings

The proposed methodology was applied to 33 cities
worldwide, including Ankara, Türkiye.

The results were compared with UN-Habitat reference
values. The study reported an R-squared value of 0.97,
indicating strong agreement between the two approaches.

The results demonstrate the potential of open spatial
data and open-source software for monitoring public
transport accessibility.

## 5. Relevance to the Proposed Project

The selected article is directly relevant to this project
because it investigates the same SDG indicator and
includes Ankara as one of its study areas.

According to Table 1 of the article, the Ankara study
area covers 537.07 square kilometers and includes
64 high-capacity and 1,032 low-capacity public
transport stops.

These values represent the datasets used in the study
rather than current official statistics for Ankara.

## 6. Contribution to System Design

The methodology of the selected article will guide
the design of the proposed spatial database.

The system will include spatial entities representing
study area boundaries, public transport stops,
transportation types, pedestrian networks, and
population distribution.

The classification of public transport stops into
low-capacity and high-capacity categories will support
different accessibility distance thresholds.

Spatial and network queries are planned to identify
areas with limited public transport accessibility and
estimate the population with convenient access.

Unlike PtAC, this project primarily focuses on the
design and implementation of a spatial database and
a GIS-based decision support system for Ankara.

## 7. Limitations

The completeness of public transport stop data,
population estimates, and pedestrian networks may
affect the accessibility results.

Informal transportation services may not be fully
represented in available datasets.

The proposed system will primarily assess spatial
accessibility rather than service quality, frequency,
or affordability.

## Reference

Nieland, S., Goletz, M., Krajzewicz, D., & Palacios Lopez, D.
(2025). Introducing PtAC – an open source tool to assess
SDG 11.2 using open data. Transportation Research
Interdisciplinary Perspectives, 32, 101516.

https://doi.org/10.1016/j.trip.2025.101516



## Scopus Indexing Verification

The selected article has been directly verified
in the Scopus database through Hacettepe
University's institutional access.

- Database: Scopus
- Document ID: 105011953252
- Publication Year: 2025
- Document Type: Article
- Access Type: Open Access
- DOI: 10.1016/j.trip.2025.101516
- Verification Date: December 7, 2026

Direct Scopus Article Link:
https://www.scopus.com/pages/publications/105011953252

Scopus Journal Source:
https://www.scopus.com/sourceid/21100943534


