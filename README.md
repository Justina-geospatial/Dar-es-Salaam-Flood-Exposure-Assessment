# Dar es Salaam Flood Exposure Assessment

**GIS-Based Assessment of Building, Road and Population Exposure to Flood Hazard in Dar es Salaam, Tanzania**

## Project Overview

This project uses Geographic Information Systems (GIS) and spatial analysis to assess the exposure of buildings, road infrastructure and population to flood hazard classes in Dar es Salaam, Tanzania.

## Study Area

- **Location:** Dar es Salaam, Tanzania
- **Area:** 1,618.38 km²
- **Coordinate Reference System:** WGS 84 / UTM Zone 37S (EPSG:32737)

## Objectives

- Assess building exposure across five flood hazard classes.
- Estimate road network length within each hazard class.
- Estimate population exposure across the hazard classes.
- Compare the exposure patterns of buildings, roads and population.

## Data Sources

| Dataset | Source |
|---|---|
| Flood hazard raster | Climate Risk Database / Resilience Academy |
| Building footprints | OpenStreetMap |
| Road network | OpenStreetMap |
| Population data (2022) | WorldPop |
| Administrative boundary | DIVA-GIS |

## Methodology

1. Spatial data acquisition and preprocessing.
2. Coordinate reference system harmonisation.
3. Flood hazard classification into five classes.
4. Building exposure assessment.
5. Road exposure estimation using 5 m interval sampling.
6. Population exposure estimation using proportional allocation.
7. Statistical analysis and cartographic visualisation.

## Main Outputs

- Study area location map.
- Flood hazard classification map.
- Building exposure map.
- Road exposure map.
- Comparative exposure chart.
- Technical project article.
- Editable QGIS project.

## Limitations

- Population estimates represent the population overlapping the available flood hazard coverage, not the entire population of Dar es Salaam.
- Population allocation assumes uniform distribution within each population raster cell.
- Road lengths are estimates derived from 5 m interval sampling.
- The assessment evaluates exposure to the supplied hazard classes; it does not independently model flood depth, probability or overall flood risk.

## Software and Tools

- QGIS
- GDAL
- Python
- QuickOSM

## Author

**JUSTINA SEBASTIAN GITUMBE**

GIS | Remote Sensing | Geospatial Analysis
