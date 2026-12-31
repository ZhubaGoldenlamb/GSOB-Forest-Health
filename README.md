
# GSOB Forest Health — Remote Sensing & Field Data

**Landscape-scale forest health monitoring using LiDAR, multispectral imagery, Python, and GIS.**

I developed a remote sensing workflow in collaboration with Los Angeles County biologists to identify potential canopy stress associated with the goldspotted oak borer (GSOB), an invasive beetle responsible for widespread oak mortality in Southern California.

By transforming publicly available aerial data into actionable maps, this research helps prioritize field investigations in areas where traditional tree surveys are difficult, hazardous, or time-intensive.

**Role:** Graduate GIS Researcher  
**Institution:** California State University, Long Beach  
**Project partners:** Los Angeles County Parks and Recreation and Fire Department  
**Research period:** August 2025–August 2026

| Key result | Value |
|---|---:|
| Pilot study area | 119 acres |
| LiDAR point density | ~18.9 points/m² |
| Canopy Height Model resolution | 1 meter |
| Shorter mean distance to stress polygons for confirmed GSOB observations | 64% |

---

## Published Research

**Peer-reviewed publication · ISPRS Archives · December 2026**

<p align="center">
  <a href="https://isprs-archives.copernicus.org/articles/L-M-2-2026/73/2026/">
    <img src="media/ISPRS_Publication.png" width="650" alt="Published research paper on geospatial approaches for monitoring goldspotted oak borer infestation and forest health in Los Angeles County">
  </a>
</p>

<p align="center">
  <strong>Click the publication to read the paper or download the PDF.</strong>
</p>

Hauser, K., **Goldenlamb, Z.**, and Sigala, H. (2026). Geospatial Approaches for Mapping and Monitoring Goldspotted Oak Borer Infestation and Forest Health in Los Angeles County, California. *International Archives of the Photogrammetry, Remote Sensing and Spatial Information Sciences*, L-M-2-2026, 73–78.

---

## Interactive ArcGIS StoryMap

**Geospatial Methods to Map and Monitor Goldspotted Oak Borer**

I developed a public-facing StoryMap that communicates our research through interactive maps, field photography, scientific explanations, and visual storytelling.

<a href="https://storymaps.arcgis.com/stories/f582b99879e34633a820c8c3b82c0b20">
  <img src="media/StoryMap_Canopy_Stress.png" width="950" alt="Interactive map showing potential GSOB-associated canopy stress in Marshall Canyon">
</a>

<p align="center">
  <strong>Click the map to explore the interactive StoryMap.</strong>
</p>

<a href="https://storymaps.arcgis.com/stories/f582b99879e34633a820c8c3b82c0b20">
  <img src="media/StoryMap_Biology.png" width="950" alt="StoryMap explaining goldspotted oak borer biology and field identification">
</a>

The StoryMap brings together cartography, interactive web mapping, environmental education, and scientific communication for technical and nontechnical audiences.

---

## Project Results

### The Challenge

Traditional GSOB surveys require biologists to physically inspect individual oak trees. In Marshall Canyon Regional Park, steep terrain, dense vegetation, poison oak, and hazardous standing dead trees restrict access beyond established trails.

As of December 2025, county biologists had surveyed 152 oak trees, approximately 37% of which were classified as infested.

### My Solution

I integrated LiDAR-derived canopy height with multispectral vegetation-health measurements to identify areas of potential canopy stress across the landscape.

The resulting polygons were evaluated against documented GSOB observations and used to guide field investigations through ArcGIS Field Maps.

### Published Findings

| Comparison group | Sample size | Mean distance to stress polygons |
|---|---:|---:|
| Confirmed GSOB observations | 57 | 8.86 m |
| Random comparison points | 57 | 24.44 m |

Confirmed GSOB observations had an approximately **64% shorter mean distance** to mapped canopy-stress polygons than random comparison points.

Preliminary field investigations identified standing dead trees and possible D-shaped GSOB exit holes near selected modeled stress areas.

The workflow provides a repeatable method for screening forest health and prioritizing field investigations beyond existing trail surveys.

---

## Python & Statistical Analysis

**[Explore my Python notebook in Google Colab](https://colab.research.google.com/drive/1jxv2Gjkr7Q2VlinR7jrI0U5qugtJ_Xw9?usp=sharing)**

I developed an exploratory remote sensing and statistical analysis workflow using Python, Google Earth Engine, and Google Colab.

The notebook demonstrates raster processing, vegetation-index calculations, spatial proximity analysis, nonparametric statistical testing, data visualization, and research documentation.

### Canopy Area Estimation

<p align="center">
  <img src="media/Colab_Canopy_Area.png" width="440" alt="Python-generated bar chart comparing total canopy area and potential canopy stress">
</p>

| Exploratory model metric | Result |
|---|---:|
| Total modeled canopy area | 169,687.91 m² |
| Potential snag / stress canopy | 42,338.41 m² |
| Canopy classified as potential stress | 24.95% |

This analysis demonstrates how remote sensing classifications can be translated into quantitative area measurements for environmental monitoring.

### Spatial Statistics

<p align="center">
  <img src="media/Colab_Statistical_Results.png" width="800" alt="Google Colab statistical output including mean and median distances and Mann-Whitney U test">
</p>

Compared distances from 123 confirmed GSOB observations and 123 randomly generated points to remotely identified canopy-stress polygons.

| Metric | Confirmed GSOB | Random points |
|---|---:|---:|
| Sample size | 123 | 123 |
| Mean distance | 8.99 m | 12.01 m |
| Median distance | 4.51 m | 6.41 m |

**Mann–Whitney U test**

- U statistic: 6,469
- Two-sided p-value: 0.049548

The exploratory analysis identified a difference between the distance distributions at the conventional 0.05 significance threshold, subject to statistical assumptions and spatial sampling limitations.

### Ethical Considerations & Documentation

<p align="center">
  <img src="media/Colab_Ethical_Considerations.png" width="460" alt="Google Colab documentation of field safety, ethical considerations, and interpretation limitations">
</p>

Documented field hazards, positional uncertainty, classification limitations, and responsible interpretation of remote sensing results.

<details>
<summary><strong>Model differences and notebook access requirements</strong></summary>

The exploratory Google Colab model and the final ArcGIS Pro model represent different implementations of the canopy-stress workflow.

The Colab results should not be interpreted as the same results reported in the published paper. Imagery, thresholds, processing methods, and analytical inputs may differ between implementations.

The published paper reports the final proximity comparison descriptively and does not establish statistical significance.

The notebook's reported count of GSOB observations within 10 meters requires further verification and is not used as a research finding here.

Running the notebook requires Google Earth Engine authentication, an appropriately configured project, and access to the input datasets.

Sharing the notebook does not automatically provide access to private Earth Engine assets. Readers may need to supply their own datasets and update the asset paths.

</details>

---

## Presentations & Professional Engagement

I have communicated my research and geospatial workflows to local government agencies, university faculty, scientific researchers, and GIS industry professionals through technical presentations, lightning talks, and panel discussions.

### Orange County GIS Users Group — December 2026

**Using LARIAC LiDAR to Monitor Forest Health in Los Angeles County Parks**

<p align="center">
  <img src="media/OC_GIS_Presentation.jpg" width="800" alt="Zhuba Goldenlamb presenting LiDAR canopy height modeling at the Orange County GIS Users Group">
</p>

Delivered a 20-minute technical presentation in Huntington Beach demonstrating how publicly available LiDAR point clouds can be processed in ArcGIS Pro to measure canopy height across an entire landscape.

Following EagleView's demonstration of aerial imagery measurement tools, I demonstrated how the underlying point-cloud data can be transformed into landscape-scale analytical products.

With Orange County joining LARIAC in 2026, the presentation generated discussions about adapting the workflow to citrus greening surveillance, urban forestry, tree planting, and natural resource management.

### Esri User Conference — 2026

**Remote Sensing of Goldspotted Oak Borer Canopy Stress in Marshall Canyon**

<p align="center">
  <img src="media/Esri_UC_Presentation.jpg" width="450" alt="Zhuba Goldenlamb presenting potential GSOB-associated canopy stress polygons at the Esri User Conference">
</p>

Delivered a lightning talk through the **Esri Young Professionals Network (YPN)** in San Diego, California.

Presented how LiDAR, multispectral imagery, spatial analysis, and ArcGIS Field Maps can support invasive forest pest monitoring and targeted field investigations.

### CSULB Master's Research Presentation — August 2026

<p align="center">
  <img src="media/CSULB_Masters_Presentation.jpg" width="800" alt="Zhuba Goldenlamb presenting master's research alongside his CSULB research team">
</p>

Presented our collaborative master's research to university faculty, graduate students, GIS professionals, and Los Angeles County project partners.

My presentation focused on LiDAR-derived canopy height, multispectral canopy-stress detection, spatial proximity analysis, and field validation.

### CalGIS — Conference Presentation & Panel Discussion

<p align="center">
  <img src="media/CalGIS_Presentation.PNG" width="330" alt="Zhuba Goldenlamb presenting a Sentinel-2 NDVI workflow at CalGIS">
  <img src="media/CalGIS_Panel.jpg" width="420" alt="Zhuba Goldenlamb participating in a CalGIS panel discussion at Esri headquarters">
</p>

Presented a Sentinel-2 remote sensing workflow for evaluating post-wildfire vegetation recovery using NDVI and participated in a professional panel discussion at Esri headquarters in Redlands, California.

These experiences represent my broader technical research and professional engagement with the California GIS community beyond the GSOB project.

### ASPRS International Technical Symposium — October 2026

**Remote Sensing of Goldspotted Oak Borer Canopy Stress in Marshall Canyon**

<p align="center">
  <a href="https://youtu.be/bNl9pBftW0M">
    <img src="https://img.youtube.com/vi/bNl9pBftW0M/hqdefault.jpg" width="700" alt="Watch Zhuba Goldenlamb's recorded ASPRS research presentation">
  </a>
</p>

<p align="center">
  <strong>Click the thumbnail to watch my five-minute research presentation.</strong>
</p>

Presented my canopy-stress detection research at the international virtual symposium and participated in a technical discussion addressing LiDAR processing, spatial validation, GPS positional uncertainty, and opportunities for individual-tree supervised machine learning.

The broader collaborative research was subsequently published in the ISPRS Archives.

### Upcoming: USC LA Geospatial Summit — February 2027

Selected to deliver a lightning talk at the **2027 LA Geospatial Summit**, hosted by the University of Southern California Spatial Sciences Institute.

The presentation will highlight regional LiDAR applications for forest health monitoring, followed by a live panel discussion with industry professionals.

---

## My Technical Contributions

### Remote Sensing & GIS

- Acquired high-density LARIAC LiDAR point clouds through USGS.
- Processed LAS datasets and generated terrain, surface, and canopy-height models in ArcGIS Pro.
- Calculated vegetation indices from multispectral aerial imagery.
- Developed a landscape-scale canopy-stress detection workflow.
- Explored watershed-segmented individual-tree crowns.
- Adapted analytical methods to accommodate GPS positional uncertainty.

### Programming & Statistical Analysis

- Developed exploratory Python and Google Earth Engine workflows.
- Generated canopy-stress polygons and quantitative area measurements.
- Calculated spatial proximity measurements and summary statistics.
- Applied the Mann–Whitney U test during exploratory model development.
- Created statistical visualizations and documented methodological limitations.

### Field Data Collection

- Configured a custom ArcGIS Field Maps application.
- Conducted preliminary field investigations.
- Collected GPS-referenced observations and photographs.
- Evaluated potential classification errors and opportunities for model refinement.

### Project Management & Communication

- Collaborated with Los Angeles County biologists to address operational monitoring needs.
- Used Kanban to manage tasks, deadlines, and research deliverables.
- Developed interactive maps, technical documentation, and a public-facing StoryMap.
- Supported project handoff through documented workflows and analytical outputs.
- Coauthored a peer-reviewed research publication.
- Presented technical findings at professional conferences and academic events.

## Technical Workflow

### 1. Data Acquisition

| Dataset | Source | Resolution / Density |
|---|---|---|
| Airborne LiDAR | LARIAC / USGS, 2023–2024 | ~18.9 points/m² |
| Nominal LiDAR point spacing | LARIAC / USGS | ~23 cm |
| Multispectral aerial imagery | USDA NAIP, 2024 | 60 cm |
| Canopy Height Model (derived) | ArcGIS Pro | 1 m |
| GSOB field observations | Los Angeles County biologists | GPS-referenced points |

Downloaded nine LiDAR tiles through the USGS National Map Downloader, converted compressed LAZ files to LAS, calculated point-cloud statistics, and created an ArcGIS Pro LAS dataset.

### 2. Canopy Height Modeling

Generated two elevation surfaces using the LAS Dataset To Raster tool in ArcGIS Pro.

| Raster | Point selection | Binning method |
|---|---|---|
| Digital Terrain Model (DTM) | Ground returns | Average |
| Digital Surface Model (DSM) | Upper surface | Maximum |

Both surfaces were generated at a 1-meter cell size.

`CHM = DSM − DTM`

Subtracting ground elevation from surface elevation produces a height-above-ground raster, allowing vegetation height to be measured across variable terrain.

### 3. Multispectral Image Analysis

Calculated the Normalized Difference Vegetation Index (NDVI) using red and near-infrared bands from 2024 NAIP aerial imagery.

`NDVI = (NIR − Red) / (NIR + Red)`

### 4. Canopy Stress Detection

Combined structural and spectral thresholds:

- **CHM > 5 m:** Tall canopy as a proxy for mature trees.
- **NDVI < 0.30:** Reduced vegetation greenness.

Qualifying pixels were grouped into polygons representing potential canopy-stress areas.

### 5. Spatial Evaluation

Calculated distances from confirmed GSOB observations to the nearest canopy-stress polygons and compared them with distances from randomly generated points.

### 6. Field Verification

Published canopy-stress polygons to ArcGIS Online and configured an ArcGIS Field Maps application for field navigation, observations, and photographic documentation.

## Interpretation & Limitations

The workflow identifies potential GSOB-associated canopy stress rather than confirmed infestation of individual trees.

Vegetation stress can result from multiple environmental factors. GPS uncertainty, imagery acquisition dates, sampling coverage, and classification thresholds influence the interpretation of results.

Random comparison points are not confirmed healthy trees, and spatial association does not establish causation or individual-tree classification accuracy.

### Why Canopy-Cluster Analysis?

I explored individual-tree classification using watershed-segmented canopy polygons.

However, the available field observations had approximately 1.5–7.6 meters of GPS positional uncertainty, which could incorrectly associate infestation observations with neighboring tree crowns.

I therefore conducted the analysis at the canopy-cluster scale, matching the analytical approach to the quality of the available field data.

## Tools & Technical Skills

| Technical area | Tools and capabilities |
|---|---|
| GIS & Spatial Analysis | ArcGIS Pro, ArcGIS Online, raster analysis, spatial proximity |
| Remote Sensing | LiDAR, LAS datasets, NAIP, NDVI, canopy-height modeling |
| Programming | Python, Google Colab, Google Earth Engine |
| Statistics | Descriptive statistics, Mann–Whitney U testing, spatial validation |
| Field Data Collection | ArcGIS Field Maps, GPS observations |
| Cartography | ArcGIS StoryMaps, interactive mapping, data visualization |
| Project Management | Kanban, technical documentation, stakeholder communication |
| Research | Scientific writing, publication, technical presentations |

## Future Research

I am interested in advancing this research through **individual-tree supervised machine learning**.

Future workflows could integrate LiDAR-derived crown segmentation, high-resolution multispectral imagery, crown-level spectral and structural metrics, and high-accuracy GPS observations to train supervised classifiers such as Random Forest.

Potential applications include invasive forest pest surveillance, urban forestry, ecological restoration monitoring, agricultural disease surveillance, and citrus greening (Huanglongbing) monitoring.

## Acknowledgements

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
