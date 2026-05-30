# Dynamic Transit Isochrone Animation

An open-source geospatial analytics tool that maps and animates urban transit accessibility. This project leverages static GTFS feeds, OpenStreetMap (OSM) networks, and temporal routing analysis to generate dynamic, animated transit isochrones showing how far a commuter can travel over time.

<p align="center">
  <img src="Outputs/isochrone output.gif" alt="Transit Isochrone Animation Demo" width="600">
</p>

## 🚀 Project Overview
This project models multi-modal accessibility by evaluating walking-and-transit service areas from a specific origin. By intersecting public transit schedules (GTFS) with network graphs extracted from OpenStreetMap, the workflow calculates temporal reachability boundaries (isochrones) at fine-grained time intervals and compiles them into a fluid video visualization.

* **Study Area:** Brooklyn, New York
* **Core Core Concepts:** Temporal network routing, public transit accessibility, dynamic traffic simulation boundaries, spatial data wrangling.

## 🛠️ Tech Stack & Libraries
* **Network Analysis:** `OSMnx`, `NetworkX`
* **Spatial Data Wrangling:** `GeoPandas`, `Pandas`, `Shapely`
* **Basemaps & Visualization:** `Contextily`, `Matplotlib`
* **Animation Assembly:** `ImageIO` (with FFMPEG plugin)

## 📁 Repository Structure
```text
├── data/
│   ├── raw/                 # Local directory for unzipped GTFS feeds (git-ignored)
│   └── processed/           # Filtered network nodes and temporal tables
├── notebooks/
│   └── Isochrone.ipynb      # Main end-to-end analysis & pipeline notebook
├── outputs/
│   ├── isochrone_demo.gif   # Animation preview for documentation
│   └── Brooklyn_isochrones.mp4 # High-resolution compiled video output
├── .gitignore               # Safe-handling for heavy spatial datasets
└── requirements.txt         # Environment dependencies
