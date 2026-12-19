# GSOB Forest Health — Remote Sensing & Field Data

How can remote sensing help identify forest decline associated with
an invasive beetle?

This **CSULB master's research project with LA County partners**
combined lidar, multispectral aerial imagery, and field observations
to examine canopy stress associated with the **goldspotted oak borer
(GSOB)** in Southern California.

**Role:** Graduate GIS Researcher — unpaid academic research  
**Institution:** California State University, Long Beach  
**Dates:** August 2025–August 2026  
**Research team:** Kevin Hauser, Zhuba Goldenlamb, and Heliodoro Sigala

---

## Explore the Project

- [Interactive StoryMap](https://storymaps.arcgis.com/stories/f582b99879e34633a820c8c3b82c0b20) — maps, methods, findings, and project context
- [View the Python notebook on GitHub](./Final_GSOB_Final_Project_ZG.ipynb) — code and saved outputs
- [Open in Google Colab](https://colab.research.google.com/drive/1jxv2Gjkr7Q2VlinR7jrI0U5qugtJ_Xw9?usp=sharing) — explore the notebook in a browser

---

## Project Overview

Field surveys for GSOB can be limited by steep terrain, dense vegetation,
and the time needed to inspect individual trees.

Our research examined how terrain characteristics, vegetation-health
measurements, and canopy-height data could supplement field observations
and support forest-health monitoring.

The project brought together **remote sensing, field-data collection,
statistical evaluation, and client communication**.

## My Contributions

- Processed lidar and multispectral aerial imagery in **ArcGIS Pro**.
- Analyzed canopy height and vegetation health to map potential canopy stress.
- Configured an **ArcGIS Field Maps** application for GPS-referenced
  observations of tree condition and beetle activity.
- Identified positional uncertainty in client-provided observations
  and adjusted the comparison workflow accordingly.
- Used **Python in Google Colab** to compare distances from confirmed
  beetle observations and random comparison points to mapped
  canopy-stress areas.
- Calculated summary statistics and applied a two-sided
  **Mann–Whitney U test** to evaluate differences between distance distributions.
- Developed a public-facing **ArcGIS StoryMap** and contributed maps
  and technical documentation.
- Used **Kanban** to track tasks and deadlines, provided progress updates
  to LA County partners, and incorporated their feedback.
- Supported project handoff by documenting methods, findings, and limitations.

## Workflow

1. Organize imagery, lidar, terrain data, and field observations.
2. Derive canopy-height and vegetation-health measurements.
3. Apply and evaluate thresholds to identify potential canopy stress.
4. Compare mapped stress areas with documented GSOB observations.
5. Evaluate distance distributions using random comparison points.
6. Communicate findings through maps, documentation, and the StoryMap.

---

## Python Analysis Notebook

The notebook documents a canopy-stress analysis and statistical comparison
using **Python, Google Colab, and Google Earth Engine**.

It includes code for:

- Calculating vegetation-health measurements from aerial imagery.
- Combining vegetation-health and canopy-height thresholds.
- Generating canopy-stress polygons.
- Measuring distances from confirmed observations and random points
  to the nearest mapped stress polygons.
- Computing summary statistics and a Mann–Whitney U test.
- Producing maps, charts, and summary tables.

### View or Run

**Read the code and saved outputs:**

[View Final_GSOB_Final_Project_ZG.ipynb on GitHub](./Final_GSOB_Final_Project_ZG.ipynb)

**Explore the notebook interactively:**

[Open the notebook in Google Colab](https://colab.research.google.com/drive/1jxv2Gjkr7Q2VlinR7jrI0U5qugtJ_Xw9?usp=sharing)

### Access Requirements

Running the notebook requires Google Earth Engine authentication,
an appropriately configured project, and access to the input datasets.

Sharing the notebook does **not** automatically provide access to
private Earth Engine assets. Readers may need to supply their own
datasets and update the asset paths.

The StoryMap and notebook may represent different stages of the analysis.
Check the imagery dates, thresholds, sample sizes, and saved outputs
before comparing results between versions.

---

## Interpretation & Limitations

The mapped output identifies **potential GSOB-associated canopy stress**,
not confirmed infestation of individual trees.

Important considerations include:

- Vegetation stress can result from multiple causes, not only GSOB.
- GPS uncertainty affects comparisons between field observations
  and remotely sensed features.
- Imagery dates and field-survey dates may differ.
- Threshold choices influence which areas are classified as stressed.
- Field observations and random comparison points may differ in
  sampling coverage and spatial distribution.
- Statistical differences in distance distributions do not establish
  causation or measure classification accuracy.

The analysis is intended to supplement field investigation,
not replace individual-tree inspection.

## Presentations & Communication

Shared project methods and findings with:

- LA County project partners
- CSULB campus audiences
- Esri User Conference attendees
- ASPRS Technical Symposium attendees

## Tools

**Mapping & Remote Sensing:**  
ArcGIS Pro · Google Earth Engine

**Field Collection & Communication:**  
ArcGIS Field Maps · ArcGIS Online · ArcGIS StoryMaps

**Programming & Analysis:**  
Python · Google Colab

## Collaboration & Responsible Sharing

This was a collaborative research project. The contributions described
above identify my role rather than attributing all team outputs to me.

Partner-provided datasets, sensitive locations, and other restricted
materials are not redistributed without authorization.

---

[Return to my GitHub profile](https://github.com/ZhubaGoldenlamb)
