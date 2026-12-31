
# GSOB Forest Health — Remote Sensing & Field Data

**Using geospatial technology to monitor forest health, detect potential invasive pest damage, and improve field survey efficiency.**

This master's research project at California State University, Long Beach (CSULB), conducted in collaboration with Los Angeles County biologists, demonstrates how high-resolution LiDAR, multispectral imagery, spatial statistics, and mobile GIS can support forest health monitoring.

My primary contribution was developing a landscape-scale remote sensing workflow to identify potential canopy stress associated with the goldspotted oak borer (GSOB), an invasive beetle responsible for widespread oak mortality in Southern California.

**Role:** Graduate GIS Researcher  
**Institution:** California State University, Long Beach  
**Project partners:** Los Angeles County Department of Parks and Recreation and Fire Department  
**Research period:** August 2025–August 2026

## Project Overview

### The Challenge

Los Angeles County biologists traditionally monitor GSOB by physically inspecting individual oak trees for signs of infestation.

These surveys are time-intensive and often restricted to accessible trail corridors because of steep terrain, dense vegetation, poison oak, and hazardous standing dead trees.

The County needed a more efficient way to assess potential canopy decline beyond existing field surveys.

### My Solution

I developed a remote sensing workflow that transforms publicly available LiDAR point clouds and multispectral aerial imagery into maps of potential canopy stress.

The workflow integrates:

- **LiDAR:** Measure vegetation height across an entire landscape.
- **Multispectral imagery:** Identify areas of reduced vegetation greenness.
- **Spatial statistics:** Evaluate relationships between modeled canopy stress and confirmed GSOB observations.
- **Mobile GIS:** Direct field investigations and collect GPS-referenced observations.

Rather than requiring biologists to inspect every tree individually, the model identifies candidate areas for targeted investigation.

### Study Area

**Marshall Canyon Regional Park — Los Angeles County, California**

Marshall Canyon is a 119-acre regional park in the foothills north of Pomona.

As of December 2025, county biologists had surveyed 152 oak trees, approximately 37% of which were classified as infested with GSOB.

This concentration of documented observations made Marshall Canyon a valuable pilot site for developing and evaluating the canopy-stress workflow.

## Key Findings

The final ArcGIS Pro model combined LiDAR-derived canopy height and vegetation greenness to identify potential GSOB-associated canopy stress.

| Validation metric | Result |
|---|---:|
| Mean distance from confirmed GSOB observations to modeled stress polygons | 8.86 m |
| Mean distance from random comparison points to modeled stress polygons | 24.44 m |
| Reduction in mean distance for confirmed GSOB observations | 64% |

Confirmed GSOB observations were substantially closer to remotely identified canopy-stress areas than randomly generated points.

Preliminary field investigations also identified standing dead oaks and possible D-shaped GSOB exit holes within several modeled canopy-stress areas.

**Management application:** The workflow provides a repeatable method for prioritizing field investigations, evaluating potential forest decline, and extending monitoring into areas where comprehensive ground surveys are difficult.

The results identify potential canopy stress rather than confirming individual-tree infestation.

## Published Research

The collaborative research was published in the **International Archives of the Photogrammetry, Remote Sensing and Spatial Information Sciences (ISPRS Archives)** in December 2026, following the ASPRS International Technical Symposium.

> Hauser, K., **Goldenlamb, Z.**, and Sigala, H. (2026). Geospatial Approaches for Mapping and Monitoring Goldspotted Oak Borer Infestation and Forest Health in Los Angeles County, California. *International Archives of the Photogrammetry, Remote Sensing and Spatial Information Sciences*, L-M-2-2026, 73–78.

**[Read the peer-reviewed publication](https://isprs-archives.copernicus.org/articles/L-M-2-2026/73/2026/)**

The open-access publication includes the complete research methodology, results, discussion, and downloadable PDF.

## My Contributions

### Remote Sensing & Spatial Analysis

- Acquired and processed high-density LARIAC LiDAR point clouds.
- Generated terrain, surface, and canopy-height models in ArcGIS Pro.
- Processed multispectral imagery and calculated vegetation indices.
- Developed a threshold-based canopy-stress detection workflow.
- Evaluated individual-tree crown segmentation and alternative classification approaches.
- Adapted the analysis to accommodate positional uncertainty in existing field observations.

### Programming & Statistical Analysis

- Developed exploratory remote sensing workflows using Python and Google Earth Engine in Google Colab.
- Generated canopy-stress polygons and calculated spatial proximity measurements.
- Evaluated distance distributions using summary statistics and a two-sided Mann–Whitney U test.
- Created statistical visualizations and documented analytical limitations.

### Field Data Collection

- Configured a custom ArcGIS Field Maps application.
- Conducted preliminary field investigations of remotely identified canopy-stress areas.
- Recorded GPS-referenced observations and photographs.
- Evaluated potential sources of classification error and opportunities for model refinement.

### Project Management & Communication

- Collaborated with Los Angeles County biologists to address operational monitoring needs.
- Used Kanban to manage research tasks, deadlines, and deliverables.
- Developed maps, technical documentation, and a public-facing ArcGIS StoryMap.
- Supported project handoff through documented workflows and analytical outputs.
- Presented research at academic conferences, professional GIS meetings, and technical panel discussions.
- Coauthored a peer-reviewed scientific publication.

## Technical Workflow

### 1. Data Acquisition

| Dataset | Source | Resolution / Density |
|---|---|---|
| Airborne LiDAR point cloud | LARIAC / USGS, 2023–2024 | ~18.9 points/m² |
| Nominal LiDAR point spacing | LARIAC / USGS | ~23 cm |
| Multispectral aerial imagery | USDA NAIP, 2024 | 60 cm |
| Canopy Height Model (derived) | ArcGIS Pro | 1 m |
| GSOB field observations | Los Angeles County biologists | GPS-referenced points |

Downloaded nine LiDAR tiles through the USGS National Map Downloader, converted compressed LAZ files to LAS, calculated point-cloud statistics, and created an ArcGIS Pro LAS dataset.

### 2. Canopy Height Modeling

Used the LAS Dataset To Raster tool in ArcGIS Pro to generate two elevation surfaces.

| Raster | Point selection | Binning method |
|---|---|---|
| Digital Terrain Model (DTM) | Ground returns | Average |
| Digital Surface Model (DSM) | Upper surface | Maximum |

Both surfaces were generated at a 1-meter cell size.

**Canopy Height Model:**

`CHM = DSM − DTM`

Subtracting ground elevation from surface elevation removes the influence of underlying terrain, allowing vegetation height to be measured consistently across the canyon.

### 3. Multispectral Image Analysis

Calculated the Normalized Difference Vegetation Index (NDVI) using red and near-infrared bands from 2024 NAIP aerial imagery.

`NDVI = (NIR − Red) / (NIR + Red)`

NDVI provides a measure of vegetation greenness that can help identify areas of reduced vegetation vigor.

### 4. Canopy Stress Detection

Combined two structural and spectral criteria:

- **CHM > 5 m:** Identify tall canopy as a proxy for mature trees.
- **NDVI < 0.30:** Identify areas of reduced vegetation greenness.

Qualifying pixels were grouped into polygons representing potential canopy-stress areas.

### 5. Spatial Evaluation

Calculated nearest distances between confirmed GSOB observations and mapped canopy-stress polygons.

Compared these distances with randomly generated points to evaluate whether documented GSOB observations were spatially associated with remotely identified canopy stress.

### 6. Field Verification

Published the modeled canopy-stress polygons to ArcGIS Online and configured an ArcGIS Field Maps application for field navigation and GPS-referenced observations.

Field investigations helped evaluate the model's practical utility and identify opportunities for threshold refinement.

## Python & Statistical Analysis

**[View my Python notebook in Google Colab](https://colab.research.google.com/drive/1jxv2Gjkr7Q2VlinR7jrI0U5qugtJ_Xw9?usp=sharing)**

I developed an exploratory Python workflow using Google Earth Engine and Google Colab to investigate alternative canopy-stress classifications and statistically evaluate their spatial relationships with confirmed GSOB observations.

The notebook demonstrates:

- Remote sensing and raster processing
- Vegetation-index calculations
- Canopy-height filtering
- Raster-to-vector conversion
- Spatial proximity analysis
- Nonparametric statistical testing
- Quantitative data visualization
- Research documentation and ethical interpretation

### Canopy Area Estimation

<p align="center">
  <img src="media/Colab_Canopy_Area.png" width="650" alt="Python bar chart comparing total canopy area and canopy classified as potential snag or stress">
</p>

*Canopy area calculations and visualization generated in Google Colab.*

The exploratory model quantified the area of canopy meeting the selected structural and spectral criteria.

| Metric | Exploratory Colab result |
|---|---:|
| Total modeled canopy area | 169,687.91 m² |
| Potential snag / stress canopy | 42,338.41 m² |
| Percentage classified as potential stress | 24.95% |

This demonstrates how remotely sensed classifications can be translated into quantitative measurements for environmental monitoring and resource management.

### Statistical Validation

<p align="center">
  <img src="media/Colab_Statistical_Results.png" width="850" alt="Google Colab output showing spatial proximity statistics and Mann-Whitney U test results">
</p>

*Python-generated proximity statistics and Mann–Whitney U test results.*

The exploratory notebook compared 123 confirmed GSOB observations with 123 randomly generated points.

| Metric | Confirmed GSOB | Random points |
|---|---:|---:|
| Sample size | 123 | 123 |
| Mean distance to stress polygons | 8.99 m | 12.01 m |
| Median distance to stress polygons | 4.51 m | 6.41 m |

**Mann–Whitney U test:**

- U statistic: 6,469
- Two-sided p-value: 0.049548

The test indicated a difference between the distance distributions at the conventional 0.05 significance threshold, subject to the assumptions of the statistical test and spatial sampling design.

### Ethical Considerations & Research Documentation

<p align="center">
  <img src="media/Colab_Ethical_Considerations.png" width="800" alt="Research notebook documenting field hazards, ethical considerations, validation methods, and interpretation limitations">
</p>

*Documentation of field safety, methodological decisions, and responsible interpretation of remote sensing outputs.*

The notebook also documents field hazards, positional uncertainty, threshold limitations, and the importance of distinguishing remotely identified canopy stress from confirmed pest infestation.

This documentation supports transparent interpretation and reproducibility of the research.

<details>
<summary><strong>Model differences and notebook access requirements</strong></summary>

The exploratory Google Colab model and the final ArcGIS Pro model represent different implementations of the canopy-stress workflow.

The Colab results shown above should not be interpreted as the same results reported in the published paper. Imagery, thresholds, processing methods, and analytical inputs may differ between implementations.

The published paper reports the final proximity comparison descriptively.

Running the notebook requires Google Earth Engine authentication, an appropriately configured project, and access to the input datasets.

Sharing the notebook does not automatically provide access to private Earth Engine assets. Readers may need to supply their own datasets and update the asset paths.

</details>

## Interpretation & Limitations

The workflow identifies potential GSOB-associated canopy stress, not confirmed infestation of individual trees.

Important considerations include:

- Vegetation stress may result from drought, other pests, disease, or environmental conditions.
- GPS positional uncertainty affects comparisons between field observations and individual tree crowns.
- Imagery and field-survey acquisition dates may differ.
- Classification thresholds influence the resulting mapped areas.
- Random comparison points are not confirmed healthy trees.
- Statistical associations do not establish causation or individual-tree classification accuracy.

### Why Canopy-Cluster Analysis?

I explored individual-tree classification using watershed-segmented canopy polygons.

However, the available field observations had approximately 1.5–7.6 meters of GPS positional uncertainty. This could incorrectly associate an infestation observation with a neighboring tree crown.

I therefore conducted the analysis at the canopy-cluster scale, aligning the spatial precision of the analytical workflow with the quality of the available reference observations.

This allowed the project to make use of the County's existing field data without introducing unreliable individual-tree training labels.

## Presentations & Professional Engagement

### Public-Facing ArcGIS StoryMap

**Geospatial Methods to Map and Monitor Goldspotted Oak Borer**

I developed a public-facing ArcGIS StoryMap to communicate our research methods, interactive maps, biological context, and findings to both technical and nontechnical audiences.

<a href="https://storymaps.arcgis.com/stories/f582b99879e34633a820c8c3b82c0b20">
  <img src="media/StoryMap_Canopy_Stress.png" width="900" alt="Interactive StoryMap showing potential GSOB-associated canopy stress polygons and confirmed field observations in Marshall Canyon">
</a>

*Interactive canopy-stress mapping and field observations in Marshall Canyon.*

<a href="https://storymaps.arcgis.com/stories/f582b99879e34633a820c8c3b82c0b20">
  <img src="media/StoryMap_Biology.png" width="900" alt="ArcGIS StoryMap explaining goldspotted oak borer biology with field photographs">
</a>

*Communicating the biology and ecological impacts of an invasive forest pest through visual storytelling.*

**[Explore the interactive ArcGIS StoryMap](https://storymaps.arcgis.com/stories/f582b99879e34633a820c8c3b82c0b20)**

The StoryMap combines scientific communication, cartography, interactive web mapping, and environmental education.

---

### Orange County GIS Users Group — December 2026

**Using LARIAC LiDAR to Monitor Forest Health in Los Angeles County Parks**

<p align="center">
  <img src="media/OC_GIS_Presentation.jpg" width="800" alt="Zhuba Goldenlamb presenting a LiDAR-derived canopy height workflow to the Orange County GIS Users Group">
</p>

*Presenting at the Orange County GIS Users Group meeting in Huntington Beach, California.*

Delivered a 20-minute technical presentation demonstrating how publicly available LiDAR point clouds can be processed in ArcGIS Pro to measure canopy height across an entire landscape.

Following EagleView's demonstration of aerial imagery measurement tools, I demonstrated how the underlying point-cloud data could be transformed into landscape-scale analytical products.

With Orange County joining LARIAC in 2026, the presentation generated discussions about adapting the workflow to citrus greening surveillance, urban tree monitoring, and natural resource management.

The event also provided opportunities to connect with GIS professionals working in conservation, tree planting, urban forestry, and local government.

---

### ASPRS International Technical Symposium — October 2026

**Remote Sensing of Goldspotted Oak Borer Canopy Stress in Marshall Canyon**

[![Watch my ASPRS research presentation](https://img.youtube.com/vi/bNl9pBftW0M/hqdefault.jpg)](https://youtu.be/bNl9pBftW0M)

*Click the thumbnail to watch my recorded five-minute research presentation.*

Presented my canopy-stress detection research at the international virtual symposium and participated in a technical panel discussion.

The presentation and discussion addressed:

- High-resolution LiDAR and multispectral image processing
- Canopy-stress detection and spatial validation
- GPS positional uncertainty
- Canopy-cluster versus individual-tree analysis
- Opportunities for supervised machine learning

The broader collaborative research was subsequently published in the ISPRS Archives.

---

### CSULB Master's Research Presentation — August 2026

<p align="center">
  <img src="media/CSULB_Masters_Presentation.jpg" width="800" alt="Zhuba Goldenlamb presenting master's research alongside his CSULB research team">
</p>

*Presenting our collaborative master's research at California State University, Long Beach.*

Presented research findings to university faculty, graduate students, GIS professionals, and Los Angeles County project partners.

My portion focused on LiDAR-derived canopy-height modeling, multispectral canopy-stress detection, spatial proximity analysis, and preliminary field validation.

---

### Esri User Conference — 2026

**Remote Sensing of Goldspotted Oak Borer Canopy Stress in Marshall Canyon**

<p align="center">
  <img src="media/Esri_UC_Presentation.jpg" width="450" alt="Zhuba Goldenlamb presenting GSOB canopy-stress mapping at the Esri User Conference">
</p>

*Presenting potential GSOB-associated canopy-stress polygons at the Esri User Conference in San Diego, California.*

Delivered a lightning talk through the **Esri Young Professionals Network (YPN)**, demonstrating how LiDAR, multispectral imagery, spatial analysis, and ArcGIS Field Maps can support invasive forest pest monitoring.

Highlighted the practical application of ArcGIS Pro for transforming high-resolution remote sensing data into useful analytical products for Los Angeles County biologists.

---

### CalGIS — Conference Presentation & Panel Discussion

<p align="center">
  <img src="media/CalGIS_Presentation.PNG" width="330" alt="Zhuba Goldenlamb presenting a Sentinel-2 NDVI workflow at CalGIS">
  <img src="media/CalGIS_Panel.jpg" width="420" alt="Zhuba Goldenlamb participating in a professional panel discussion at CalGIS">
</p>

*Presenting remote sensing research and participating in a professional panel discussion at Esri headquarters in Redlands, California.*

Presented a Sentinel-2 remote sensing workflow for evaluating post-wildfire vegetation recovery using NDVI.

Also participated in a professional panel discussion, engaging with the California geospatial community.

These experiences demonstrate my broader ability to communicate technical GIS methodologies and participate in professional discussions beyond the GSOB research project.

---

### Upcoming: USC LA Geospatial Summit — February 2027

Selected to deliver a lightning talk at the 2027 LA Geospatial Summit, hosted by the University of Southern California Spatial Sciences Institute.

The presentation will highlight the application of regional LiDAR and multispectral imagery to forest health monitoring, followed by a panel discussion with industry professionals.

## Tools & Technical Skills

| Technical area | Tools and capabilities |
|---|---|
| GIS & Spatial Analysis | ArcGIS Pro, ArcGIS Online, spatial proximity analysis, raster analysis |
| Remote Sensing | LiDAR point clouds, LAS datasets, NAIP, NDVI, canopy-height modeling |
| Programming | Python, Google Colab, Google Earth Engine |
| Statistical Analysis | Descriptive statistics, Mann–Whitney U testing, spatial validation |
| Field Data Collection | ArcGIS Field Maps, GPS-referenced observations |
| Cartography & Communication | ArcGIS StoryMaps, interactive web mapping, data visualization |
| Project Management | Kanban, technical documentation, stakeholder communication |
| Research | Scientific writing, research publication, technical presentations |

## Future Research

I am interested in advancing this research through **individual-tree supervised machine learning**.

With accurately geolocated field observations and delineated tree crowns, future workflows could integrate:

- LiDAR-derived individual-tree crown segmentation
- High-resolution multispectral imagery
- Crown-level spectral and structural metrics
- High-accuracy GPS reference observations
- Supervised classification algorithms such as Random Forest
- Independent training and validation datasets

Potential applications include invasive forest pest surveillance, urban tree inventories, ecological restoration monitoring, agricultural disease surveillance, and citrus greening (Huanglongbing) monitoring.

The long-term objective is to advance landscape-scale canopy-stress screening toward more precise individual-tree classification.

## Acknowledgements

Thank you to the project partners, research collaborators, and faculty who supported this work.

**Los Angeles County Department of Parks and Recreation**

- Cristhian Mace

**Los Angeles County Fire Department**

- Wen Wang
- Sam Wiles

**California State University, Long Beach**

- Kevin Hauser — Research collaborator
- Heliodoro Sigala — Research collaborator
- Dr. Steve Steinberg
- Dr. Jon Ocón
- Dr. Suzanne Perlitsh
- Scott Winslow

## Collaboration & Responsible Sharing

This was a collaborative master's research project. The contributions described in this repository identify my individual role and technical workflow rather than attributing all team outputs to me.

Partner-provided datasets, sensitive locations, and other restricted materials are not redistributed without authorization.

The published research paper is available under the Creative Commons Attribution 4.0 International license.

---

[Return to my GitHub profile](https://github.com/ZhubaGoldenlamb)
