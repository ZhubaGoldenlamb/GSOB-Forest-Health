
# GSOB Forest Health — Remote Sensing & Field Data

[![Publication](https://img.shields.io/badge/Publication-ISPRS%20Archives-blue)](https://doi.org/10.5194/isprs-archives-L-M-2-2026-73-2026)
[![ArcGIS](https://img.shields.io/badge/GIS-ArcGIS%20Pro-green)](https://www.esri.com/en-us/arcgis/products/arcgis-pro/overview)
[![Python](https://img.shields.io/badge/Programming-Python-yellow)](https://www.python.org/)
[![Remote Sensing](https://img.shields.io/badge/Remote%20Sensing-LiDAR%20%26%20Multispectral-darkgreen)](#workflow)

**How can remote sensing help identify forest decline associated with an invasive beetle?**

This **CSULB master's research project with Los Angeles County partners** combined high-resolution LiDAR, multispectral aerial imagery, spatial analysis, and field observations to examine canopy stress associated with the **goldspotted oak borer (GSOB)** in Southern California.

**Role:** Graduate GIS Researcher — Academic Research  
**Institution:** California State University, Long Beach  
**Dates:** August 2025–August 2026  
**Research team:** Kevin Hauser, Zhuba Goldenlamb, and Heliodoro Sigala

## Published Research

Our research was published in the **International Archives of the Photogrammetry, Remote Sensing and Spatial Information Sciences (ISPRS Archives)** in December 2026, following the ASPRS International Technical Symposium.

> Hauser, K., **Goldenlamb, Z.**, and Sigala, H. (2026). Geospatial Approaches for Mapping and Monitoring Goldspotted Oak Borer Infestation and Forest Health in Los Angeles County, California. *International Archives of the Photogrammetry, Remote Sensing and Spatial Information Sciences*, L-M-2-2026, 73–78.

- [Read the peer-reviewed publication](https://isprs-archives.copernicus.org/articles/L-M-2-2026/73/2026/)
- [Download the full research paper (PDF)](https://isprs-archives.copernicus.org/articles/L-M-2-2026/73/2026/isprs-archives-L-M-2-2026-73-2026.pdf)
- [DOI: 10.5194/isprs-archives-L-M-2-2026-73-2026](https://doi.org/10.5194/isprs-archives-L-M-2-2026-73-2026)

The publication is open access under the Creative Commons Attribution 4.0 International license.

## Explore the Project

- [Interactive ArcGIS StoryMap](https://storymaps.arcgis.com/stories/f582b99879e34633a820c8c3b82c0b20) — maps, methods, findings, and project context
- [Python notebook in Google Colab](https://colab.research.google.com/drive/1jxv2Gjkr7Q2VlinR7jrI0U5qugtJ_Xw9?usp=sharing) — code, statistical analysis, and visualizations
- [ASPRS International Technical Symposium presentation](https://youtu.be/bNl9pBftW0M) — recorded research presentation
- [Published research paper](https://isprs-archives.copernicus.org/articles/L-M-2-2026/73/2026/) — methodology, results, and discussion

## Research Presentation

**Remote Sensing of Goldspotted Oak Borer Canopy Stress in Marshall Canyon**

2026 ASPRS International Technical Symposium

[![Watch my ASPRS research presentation](https://img.youtube.com/vi/bNl9pBftW0M/hqdefault.jpg)](https://youtu.be/bNl9pBftW0M)

*Click the image above to watch my recorded presentation covering LiDAR processing, canopy-stress detection, spatial validation, and field verification.*

---

## Project Overview

The goldspotted oak borer (*Agrilus auroguttatus*) is an invasive beetle responsible for widespread oak mortality throughout Southern California.

Traditional field surveys can be limited by steep terrain, dense vegetation, poison oak, unstable dead trees, and the time needed to inspect individual trees.

Working with Los Angeles County biologists, our research examined how terrain characteristics, vegetation-health measurements, and canopy-height data could supplement field observations and support forest-health monitoring.

My primary research focused on transforming publicly available LiDAR point clouds and multispectral aerial imagery into a **landscape-scale canopy-stress detection model**.

The project brought together **remote sensing, field-data collection, statistical evaluation, technical documentation, and client communication**.

## Study Area

**Marshall Canyon Regional Park — Los Angeles County, California**

Marshall Canyon was selected as a pilot site because of its documented GSOB infestations and the availability of field observations collected by county biologists.

As of December 2025, county biologists had surveyed 152 oak trees, approximately 37% of which were classified as infested with GSOB.

The objective was to identify additional areas of potential canopy stress, including locations beyond existing trail-based surveys.

## Data Sources

| Dataset | Source | Spatial Resolution / Density |
|---|---|---|
| Airborne LiDAR point cloud | LARIAC / USGS, 2023–2024 | ~18.9 points/m² |
| Nominal LiDAR point spacing | LARIAC / USGS | ~0.23 m |
| Multispectral aerial imagery | USDA NAIP, 2024 | 0.60 m |
| Canopy Height Model (derived) | LiDAR processing in ArcGIS Pro | 1 m |
| GSOB field observations | Los Angeles County biologists | GPS-referenced observations |

The original LiDAR point clouds were acquired through the USGS National Map Downloader and processed in ArcGIS Pro.

## Key Findings

The canopy-stress workflow integrated a 1-meter LiDAR-derived **Canopy Height Model (CHM)** with 60-centimeter National Agricultural Imagery Program (NAIP) multispectral imagery.

Areas meeting both structural and spectral thresholds were classified as potential canopy stress:

- **CHM > 5 meters** — isolate tall canopy as a proxy for mature trees.
- **NDVI < 0.30** — identify canopy exhibiting reduced vegetation greenness.

| Comparison group | Mean distance to canopy stress |
|---|---:|
| Confirmed GSOB observations | 8.86 m |
| Random comparison points | 24.44 m |

Confirmed GSOB observations had an approximately **64% shorter mean distance** to mapped canopy-stress polygons than randomly generated points.

Preliminary field verification identified standing dead trees and possible D-shaped GSOB exit holes within several remotely identified stress areas.

These findings support the use of remote sensing to prioritize field investigations and evaluate the spatial distribution of potential invasive pest-associated canopy stress.

## My Contributions

- Acquired high-density LARIAC LiDAR point clouds through the **USGS National Map Downloader**.
- Converted LAZ files to LAS and organized nine tiles into an ArcGIS Pro LAS dataset.
- Generated Digital Terrain Models (DTM) and Digital Surface Models (DSM) using average and maximum binning.
- Derived a 1-meter Canopy Height Model by subtracting terrain elevation from surface elevation.
- Processed multispectral aerial imagery and calculated NDVI in **ArcGIS Pro**.
- Integrated structural and spectral thresholds to map potential canopy stress.
- Configured an **ArcGIS Field Maps** application for GPS-referenced observations of tree condition and beetle activity.
- Identified positional uncertainty in client-provided observations and adapted the analysis to the canopy-cluster scale.
- Explored watershed-segmented individual-tree crown polygons as a potential object-based classification workflow.
- Used **Python in Google Colab** to compare distances from confirmed beetle observations and random comparison points to mapped canopy-stress areas.
- Calculated summary statistics and applied a two-sided **Mann–Whitney U test** during exploratory workflow development.
- Developed a public-facing **ArcGIS StoryMap** and contributed maps and technical documentation.
- Used **Kanban** to track tasks and deadlines, provided progress updates to LA County partners, and incorporated their feedback.
- Supported project handoff by documenting methods, findings, and limitations.
- Communicated research findings through academic presentations, professional conferences, and industry panel discussions.
- Coauthored a peer-reviewed research paper published in the **ISPRS Archives**.

## Workflow

### 1. LiDAR Acquisition and Preparation

- Download LARIAC LiDAR point-cloud tiles through USGS.
- Convert compressed LAZ files to LAS.
- Calculate LAS statistics and inspect point classifications.
- Create a LAS dataset referencing the nine tiles covering Marshall Canyon.

### 2. Canopy Height Modeling

Use the LAS Dataset To Raster tool in ArcGIS Pro to generate two elevation surfaces:

| Raster | Point selection | Binning method |
|---|---|---|
| Digital Terrain Model (DTM) | Ground returns | Average |
| Digital Surface Model (DSM) | Upper surface | Maximum |

Both surfaces were generated at a 1-meter cell size.

Calculate canopy height using:

```text
CHM = DSM − DTM
```

Subtracting terrain elevation from surface elevation normalizes the data relative to the local ground surface, allowing vegetation height to be measured across variable topography.

### 3. Multispectral Image Analysis

Calculate the Normalized Difference Vegetation Index (NDVI) from 2024 NAIP imagery:

```text
NDVI = (NIR − Red) / (NIR + Red)
```

NDVI provides a measure of vegetation greenness based on the contrast between near-infrared and red spectral responses.

### 4. Canopy Stress Detection

Combine the structural and spectral thresholds:

```text
CHM > 5 m AND NDVI < 0.30
```

Group qualifying pixels into polygons representing potential canopy-stress areas.

### 5. Spatial and Statistical Evaluation

- Calculate nearest distances from confirmed GSOB observations to canopy-stress polygons.
- Generate random comparison points.
- Compare distance distributions and summary statistics.
- Evaluate statistical differences using Python and the Mann–Whitney U test during exploratory model development.

### 6. Field Verification

- Publish canopy-stress polygons to ArcGIS Online.
- Configure an ArcGIS Field Maps application.
- Navigate to accessible candidate locations.
- Record GPS-referenced observations and photographs.
- Evaluate potential GSOB indicators and alternative sources of canopy stress.

### 7. Research Communication and Data Handoff

- Develop maps, visualizations, and technical documentation.
- Publish an interactive ArcGIS StoryMap.
- Present findings to county biologists, academic audiences, and GIS professionals.
- Deliver documented datasets and analytical outputs to project partners.

## Python Notebook

The [Google Colab notebook](https://colab.research.google.com/drive/1jxv2Gjkr7Q2VlinR7jrI0U5qugtJ_Xw9?usp=sharing) documents exploratory canopy-stress mapping and statistical evaluation using **Python and Google Earth Engine**.

It includes:

- Vegetation-index calculations
- Canopy-height filtering
- Raster classification
- Stress-polygon generation
- Spatial proximity measurements
- Summary statistics
- Mann–Whitney U testing
- Data visualization

### Access Requirements

The notebook can be viewed through the link above. Running it requires Google Earth Engine authentication, an appropriately configured project, and access to the input datasets.

Sharing the notebook does **not** automatically provide access to private Earth Engine assets. Readers may need to supply their own datasets and update the asset paths.

The StoryMap, notebook, conference presentations, and published paper may represent different stages of the analysis. Check imagery dates, thresholds, sample sizes, and saved outputs before comparing results between versions.

The published paper reports the final proximity comparison descriptively. Exploratory statistical testing should be interpreted within the context of the corresponding model version and input data.

## Interpretation & Limitations

The mapped output identifies **potential GSOB-associated canopy stress**, not confirmed infestation of individual trees.

- Vegetation stress can result from multiple causes, not only GSOB.
- GPS uncertainty affects comparisons between field observations and remotely sensed features.
- Imagery dates and field-survey dates may differ.
- Threshold choices influence which areas are classified as stressed.
- Field observations and random comparison points may differ in sampling coverage and spatial distribution.
- Random comparison points are not confirmed healthy trees.
- Spatial proximity does not establish causation or measure individual-tree classification accuracy.

### Why Canopy-Cluster Analysis?

An individual-tree classification approach was explored using watershed-segmented canopy polygons.

However, the existing field observations had approximately 1.5–7.6 meters of GPS positional uncertainty. At the individual-tree scale, this uncertainty could incorrectly associate a confirmed infestation observation with a neighboring crown.

The analysis was therefore intentionally conducted at the **canopy-cluster scale**, aligning the spatial precision of the model with the quality of the available field observations.

The workflow supplements field investigation rather than replacing it.

## Future Research

I am interested in extending this research through **individual-tree supervised machine learning**, integrating:

- LiDAR-derived individual crown segmentation
- High-resolution multispectral imagery
- Crown-level spectral and structural metrics
- High-accuracy GPS field observations
- Supervised classification algorithms such as Random Forest
- Independent training and validation datasets

Potential applications include:

- Invasive forest pest surveillance
- Urban tree inventories
- Tree planting and restoration monitoring
- Agricultural disease surveillance
- Citrus greening (Huanglongbing) monitoring
- Long-term vegetation health assessment

With sufficiently accurate reference observations, these approaches could help move landscape-scale canopy-stress detection toward individual-tree classification.

---

## Presentations & Professional Engagement

### Orange County GIS Users Group — December 2026

**Using LARIAC LiDAR to Monitor Forest Health in Los Angeles County Parks**

<p align="center">
  <img src="media/OC_GIS_Presentation.jpg" width="800" alt="Zhuba Goldenlamb presenting a LiDAR-derived canopy height workflow to the Orange County GIS Users Group">
</p>

*Presenting at the Orange County GIS Users Group meeting in Huntington Beach, California.*

Delivered a 20-minute technical presentation demonstrating how publicly available LiDAR point clouds can be processed in ArcGIS Pro to measure canopy height across an entire landscape.

Following EagleView's demonstration of aerial imagery measurement tools, I demonstrated how underlying point-cloud data can be transformed into landscape-scale analytical products for natural resource management.

With Orange County joining LARIAC in 2026, the presentation generated discussions about adapting the workflow to citrus greening surveillance, urban tree monitoring, and other regional environmental management applications.

The event also provided opportunities to connect with GIS professionals working in conservation, tree planting, urban forestry, and local government.

### ASPRS International Technical Symposium — October 2026

**Remote Sensing of Goldspotted Oak Borer Canopy Stress in Marshall Canyon**

[![Watch my ASPRS presentation](https://img.youtube.com/vi/bNl9pBftW0M/hqdefault.jpg)](https://youtu.be/bNl9pBftW0M)

Presented my canopy-stress detection research at the international virtual symposium and participated in a technical panel discussion.

Topics included:

- High-resolution LiDAR processing
- Multispectral image analysis
- Spatial validation
- GPS positional uncertainty
- Canopy-cluster versus individual-tree analysis
- Opportunities for supervised machine learning

The broader collaborative research was subsequently published in the ISPRS Archives.

[Watch the presentation](https://youtu.be/bNl9pBftW0M) | [Read the publication](https://doi.org/10.5194/isprs-archives-L-M-2-2026-73-2026)

### CSULB Master's Research Presentation — August 2026

<p align="center">
  <img src="media/CSULB_Masters_Presentation.jpg" width="800" alt="Zhuba Goldenlamb presenting master's research alongside Kevin Hauser and Heliodoro Sigala">
</p>

*Presenting our collaborative master's research at California State University, Long Beach.*

Presented our research to university faculty, graduate students, GIS professionals, and Los Angeles County project partners.

My portion focused on LiDAR-derived canopy-height modeling, multispectral canopy-stress detection, spatial proximity analysis, and preliminary field validation.

### Esri User Conference — 2026

**Remote Sensing of Goldspotted Oak Borer Canopy Stress in Marshall Canyon**

<p align="center">
  <img src="media/Esri_UC_Presentation.jpg" width="450" alt="Zhuba Goldenlamb presenting GSOB canopy-stress mapping at the 2026 Esri User Conference">
</p>

*Presenting potential GSOB-associated canopy-stress polygons at the Esri User Conference in San Diego, California.*

Delivered a lightning talk through the **Esri Young Professionals Network (YPN)**, demonstrating how LiDAR, multispectral imagery, spatial analysis, and ArcGIS Field Maps can support invasive forest pest monitoring.

Highlighted the practical application of ArcGIS Pro for transforming high-resolution remote sensing data into actionable maps for Los Angeles County biologists.

### CalGIS — Conference Presentation & Panel Discussion

<p align="center">
  <img src="media/CalGIS_Presentation.PNG" width="330" alt="Zhuba Goldenlamb presenting a Sentinel-2 NDVI workflow at CalGIS">
  <img src="media/CalGIS_Panel.jpg" width="420" alt="Zhuba Goldenlamb participating in a professional panel discussion at CalGIS">
</p>

*Presenting a remote sensing workflow and participating in a professional panel discussion at CalGIS at Esri headquarters in Redlands, California.*

Presented a Sentinel-2 remote sensing workflow for evaluating post-wildfire vegetation recovery using the Normalized Difference Vegetation Index (NDVI).

Also participated in a professional panel discussion, engaging with the California geospatial community.

These experiences demonstrate my broader ability to communicate technical GIS methodologies, present research findings, and participate in professional discussions beyond the GSOB research project.

### Upcoming: USC LA Geospatial Summit — February 2027

Selected to deliver a lightning talk at the **2027 LA Geospatial Summit**, hosted by the University of Southern California Spatial Sciences Institute.

The presentation will highlight the application of regional LiDAR and multispectral imagery to forest-health monitoring, followed by a panel discussion with industry professionals.

---

## Tools & Technical Skills

**Mapping & Remote Sensing:**  
ArcGIS Pro · Google Earth Engine · LiDAR Point Clouds · NAIP Imagery · Raster Analysis · NDVI · Canopy Height Modeling

**Field Collection & Communication:**  
ArcGIS Field Maps · ArcGIS Online · ArcGIS StoryMaps · GPS Field Observations · Cartography

**Programming & Analysis:**  
Python · Google Colab · Spatial Statistics · Mann–Whitney U Testing · Data Visualization

**Project Management & Research:**  
Kanban · Technical Documentation · Client Communication · Scientific Writing · Research Publication · Public Speaking

## Acknowledgements

Thank you to our project partners, collaborators, and faculty advisors.

**Los Angeles County Department of Parks and Recreation**

- Cristhian Mace

**Los Angeles County Fire Department**

- Wen Wang
- Sam Wiles

**California State University, Long Beach**

- Kevin Hauser
- Heliodoro Sigala
- Dr. Steve Steinberg
- Dr. Jon Ocón
- Dr. Suzanne Perlitsh
- Scott Winslow

## Collaboration & Responsible Sharing

This was a collaborative research project. The contributions described above identify my role rather than attributing all team outputs to me.

Partner-provided datasets, sensitive locations, and other restricted materials are not redistributed without authorization.

The published research paper is available under the Creative Commons Attribution 4.0 International license.

---

[Return to my GitHub profile](https://github.com/ZhubaGoldenlamb)
