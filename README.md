# Analyzing Evacuation Bottlenecks During Hurricane Katrina

Anu Maddali | Tufts University | CEE 187 | Fall 2025

## Background

The impact of Hurricane Katrina was not just a result of the intensity of the storm, but also the physical geography and existing infrastructure of southeastern Louisiana.

The goal of this project was to understand how the spatial relationship between flood risk and evacuation infrastructure contributed to the vulnerability of evacuation routes during Hurricane Katrina. I specifically focused on Interstate 10, which served as a major evacuation route for New Orleans and the surrounding areas.

## Data

The analysis was conducted in ArcGIS Pro using the following datasets:

| Dataset | Source |
|---|---|
| Louisiana parish boundaries | IPUMS NHGIS |
| Major rivers and water bodies | USGS / ESRI ArcGIS Archive |
| Evacuation road network | Louisiana DOTD / ESRI ArcGIS Archive |
| Hurricane Katrina track | NOAA |
| Digital Elevation Model (DEM) | USGS 3DEP / OpenTopography |

All spatial data was processed using the NAD 1983 StatePlane Louisiana Offshore FIPS 1703 (Meters) coordinate system.

## Methodology

The analysis consisted of three main steps:

### Identifying the evacuation network

I created a 50-mile buffer around the hurricane track to define the area of study. I then filtered the existing road network to isolate Interstate 10.

### Modeling flood risk

I created a composite flood risk model using elevation and proximity to major rivers.

- Clipped the 10-meter resolution DEM to the hurricane impact buffer.
- Calculated river proximity using the Euclidean Distance tool.
- Reclassified both raster layers onto a risk scale of 1 to 10.
- Combined the two layers using Raster Calculator.

The workflow was developed using ArcGIS Pro ModelBuilder.

### Identifying evacuation bottlenecks

I overlaid Interstate 10 with the composite flood risk surface to identify where the evacuation corridor intersected with areas of high modeled flood risk.

## Results

The analysis identified a vulnerable section of Interstate 10 between Lake Pontchartrain and the Mississippi River. This section of the evacuation corridor was located within one of the highest-risk areas identified by the composite flood risk model.

The findings highlight the importance of accounting for physical geography and environmental hazards when planning evacuation infrastructure, rather than focusing solely on connectivity and road capacity.

## Limitations and Future Work

The flood risk model only accounts for elevation and river proximity. It does not account for levee failures, storm surge, or rainfall, which were all significant contributors to flooding during Hurricane Katrina.

The analysis also focuses specifically on Interstate 10 rather than the broader evacuation network.

Future work could compare the evacuation infrastructure in 2005 with the current road network to determine whether infrastructure planning has addressed these spatial vulnerabilities.

## Tools and Techniques

- ArcGIS Pro
- ModelBuilder
- Raster Calculator
- Euclidean Distance
- Raster reclassification
- Spatial overlay analysis
- Buffer analysis
- Geospatial data visualization

## Research Materials

The original ArcGIS project files are no longer available. This repository documents the methodology, visualizations, and findings from the original analysis.

The final paper and map are in the repo. 
