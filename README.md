# NDVI Based Analysis of Mining Impacts on Vegetation in Bor Serbia Using GIS and Remote Sensing

This repository presents a GIS and remote sensing based spatial assessment of vegetation changes associated with mining activities in the City of Bor, Serbia, using Landsat 9 satellite imagery and the Normalized Difference Vegetation Index (NDVI).

The project integrates Geographic Information Systems (GIS), satellite remote sensing, temporal vegetation analysis, zonal statistics, and spatial buffer modeling in order to evaluate the influence of mining activities on vegetation dynamics during the 2023–2025 period.

The workflow demonstrates how freely available satellite data and GIS based spatial analysis can support environmental monitoring, mining impact assessment, vegetation degradation analysis, and spatial interpretation of anthropogenic environmental pressures.

# Project Objective

The primary objective of the study was to analyze spatial and temporal changes in vegetation cover within the influence zones of active mining areas in Bor using NDVI based remote sensing analysis.

The analysis aimed to:

- detect vegetation degradation patterns,
- evaluate temporal NDVI dynamics,
- compare vegetation conditions between mining influence zones and control areas,
- quantify spatial extent of vegetation change,
- and assess the environmental influence of mining activities on surrounding ecosystems.

# Study Area

The analysis was conducted within the territory of the City of Bor located in eastern Serbia.

The study area includes four major mining sites:

- Bor Mine,
- Veliki Krivelj Mine,
- Cerovo Mine,
- and Borska Reka Mine.

The region represents one of the most significant mining and metallurgical areas in Serbia, characterized by long term copper extraction activities and intensive anthropogenic environmental pressures. :contentReference[oaicite:0]{index=0}

# Data Sources and Software

The analysis was performed using:

- Landsat 9 OLI/TIRS Level 2 satellite imagery,
- USGS EarthExplorer data,
- QGIS 3.28 LTR,
- Data Plotly plugin,
- and GIS based zonal statistics analysis. :contentReference[oaicite:1]{index=1}

All spatial data were processed in:

- EPSG:32634 (UTM Zone 34N, WGS 84).

Cloud cover thresholds below 10% were used in order to ensure reliable NDVI interpretation. :contentReference[oaicite:2]{index=2}

# GIS and Remote Sensing Methodology

## Mining Influence Zones

Spatial buffer zones were generated around each mining location in order to evaluate vegetation response at different distances from mining activities.

The following spatial zones were defined:

- 500 m buffer zone → immediate mining influence,
- 1 km buffer zone → moderate influence,
- 2 km buffer zone → extended influence,
- control zone → areas outside all mining influence buffers. :contentReference[oaicite:3]{index=3}

The control zone was used as a reference area for comparison of natural vegetation dynamics and broader climatic influences.

# NDVI Analysis

Vegetation dynamics were evaluated using the:

## Normalized Difference Vegetation Index (NDVI)

computed from Landsat 9 spectral bands:

- Near Infrared (NIR – Band 5),
- Red spectrum (RED – Band 4). :contentReference[oaicite:4]{index=4}

NDVI values range from:

- -1 → non vegetated surfaces,
- to +1 → dense healthy vegetation.

Higher NDVI values indicate healthier and denser vegetation cover, while lower values indicate vegetation degradation or absence of vegetation.

NDVI layers were generated separately for:

- 2023,
- 2024,
- and 2025.

# Zonal Statistics and Temporal Analysis

Average NDVI values were calculated for each spatial zone using GIS based zonal statistics analysis.

The workflow enabled:

- comparison of NDVI values between influence zones,
- temporal trend assessment,
- quantification of vegetation degradation,
- and detection of vegetation recovery patterns.

The results were additionally analyzed through statistical charts and temporal NDVI change assessment. :contentReference[oaicite:5]{index=5}

# Key Findings

The analysis identified measurable vegetation changes within the mining influence zones during the 2023–2025 period.

The results demonstrated:

- a general decrease in NDVI values during 2023–2024,
- partial vegetation recovery during 2025,
- spatial variability of degradation intensity,
- and the combined influence of mining activities and climatic conditions on vegetation dynamics. :contentReference[oaicite:6]{index=6}

Unexpectedly, the control zone exhibited the strongest relative NDVI decrease, suggesting that regional climatic stress, particularly drought conditions, played a major role in vegetation degradation during the study period. :contentReference[oaicite:7]{index=7}

The analysis confirmed that mining activities contribute to vegetation degradation, although environmental responses are influenced by both anthropogenic and natural factors.

# Spatial Interpretation

The spatial analysis demonstrated that:

- vegetation degradation patterns extend beyond immediate mining areas,
- mining related environmental influence can be detected up to 2 km from mining locations,
- and spatial vegetation dynamics require long term monitoring approaches integrating both remote sensing and environmental datasets. :contentReference[oaicite:8]{index=8}

# Software and Analytical Methods

## GIS and Spatial Analysis

- QGIS
- Spatial buffer analysis
- Raster processing
- Zonal statistics
- Thematic mapping
- Spatial visualization

## Remote Sensing Methods

- Landsat 9 processing
- NDVI computation
- Temporal vegetation analysis
- Satellite image interpretation
- Environmental change detection

# Repository Contents

- NDVI maps
- Spatial mining influence zone maps
- Vegetation degradation maps
- Temporal comparison maps
- GIS visualizations
- Remote sensing outputs
- Cartographic layouts

# Scientific and Practical Relevance

This repository demonstrates how GIS and remote sensing approaches can support:

- mining impact assessment,
- environmental monitoring,
- vegetation degradation analysis,
- spatial ecological interpretation,
- and GIS based environmental decision support.

The workflow may also serve as a methodological framework for future studies integrating satellite remote sensing, spatial analysis, and environmental monitoring in mining affected regions.

# Contact

For additional methodological details, collaboration opportunities, or GIS related research inquiries, feel free to connect with me on LinkedIn.

[LinkedIn Profile](https://linkedin.com/in/jelena-lukic-bb84232b5)

# Author

Jelena Lukić  
Environmental Monitoring Specialist | GIS & Spatial Analytics
