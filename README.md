# 🌍 Groundwater Potential Mapping of Kerala using Google Earth Engine

A GIS-based groundwater potential assessment of **Kerala, India**, using **Google Earth Engine (GEE)**, Remote Sensing, and Multi-Criteria Decision Analysis (MCDA). This project integrates satellite imagery and terrain analysis to identify groundwater recharge potential across the state.

![License](https://img.shields.io/badge/Platform-Google%20Earth%20Engine-green)
![Language](https://img.shields.io/badge/Language-JavaScript-yellow)
![Domain](https://img.shields.io/badge/Domain-Remote%20Sensing-blue)
![GIS](https://img.shields.io/badge/GIS-Spatial%20Analysis-orange)

---

## 📖 Overview

Groundwater is one of the most valuable freshwater resources, playing a vital role in agriculture, domestic supply, and industrial development. Identifying potential groundwater recharge zones helps in sustainable water resource planning and management.

This project utilizes cloud-based geospatial analysis in **Google Earth Engine** to process multiple datasets and generate a **Groundwater Potential Map** for Kerala.

The methodology integrates:

- 🛰️ Sentinel-2 Surface Reflectance
- 🏔️ SRTM Digital Elevation Model (DEM)
- 🌊 HydroSHEDS Flow Accumulation
- 🗺️ Kerala Administrative Boundary

These datasets are combined using **Weighted Overlay Analysis (MCDA)** to classify groundwater potential into different suitability zones.

---

## ✨ Features

- Kerala-wide groundwater potential assessment
- Digital Elevation Model (DEM) generation
- Terrain slope analysis
- NDVI computation using Sentinel-2 imagery
- Land Use/Land Cover (LULC) suitability mapping
- Drainage density analysis using HydroSHEDS
- Multi-Criteria Decision Analysis (MCDA)
- Weighted Overlay groundwater suitability model
- Groundwater zonation into:
  - Low
  - Moderate
  - High
  - Very High
- Area statistics generation for each groundwater class

---

## 🛰️ Datasets Used

| Dataset | Source | Resolution | Purpose |
|----------|--------|------------|---------|
| Sentinel-2 Surface Reflectance | Copernicus | 10 m | NDVI & Vegetation Analysis |
| SRTM DEM | USGS | 30 m | Elevation & Slope |
| HydroSHEDS Flow Accumulation | WWF | 15 Arc-Second | Drainage Density |
| Kerala District Boundary | Administrative Boundary | Vector | Study Area |

---

## 🛠️ Technologies Used

- Google Earth Engine (GEE)
- JavaScript
- Remote Sensing
- Geographic Information Systems (GIS)
- Spatial Analysis
- Raster Processing
- Multi-Criteria Decision Analysis (MCDA)

---

## 📂 Project Workflow

```text
Study Area Selection
        │
        ▼
Data Collection
(Sentinel-2, SRTM DEM, HydroSHEDS)
        │
        ▼
Data Pre-processing
        │
        ▼
DEM Generation
        │
        ▼
Slope Analysis
        │
        ▼
NDVI Calculation
        │
        ▼
LULC Suitability Mapping
        │
        ▼
Drainage Density Analysis
        │
        ▼
Weighted Overlay Analysis
        │
        ▼
Groundwater Potential Mapping
        │
        ▼
Area Statistics & Visualization
```

---

## 📊 Methodology

The groundwater potential model was developed by integrating three thematic layers:

| Layer | Weight |
|--------|--------|
| Slope | 35% |
| LULC Suitability | 35% |
| Drainage Density | 30% |

### Groundwater Potential Index (GWPI)

```
GWPI = (Slope × 0.35)
     + (LULC × 0.35)
     + (Drainage Density × 0.30)
```

The final raster was classified into four groundwater potential zones:

- 🔴 Low
- 🟠 Moderate
- 🟡 High
- 🟢 Very High

---

## 📈 Results

The analysis successfully generated a groundwater potential map for Kerala.

### Groundwater Potential Statistics

| Zone | Area (km²) | Percentage |
|------|-----------:|-----------:|
| Low | 7.27 | 0.02% |
| Moderate | 379.37 | 0.98% |
| High | 11,830.50 | 30.45% |
| Very High | 26,641.04 | 68.56% |

The results indicate that a significant portion of Kerala falls within the **High** and **Very High** groundwater potential categories due to favorable topography, vegetation cover, and drainage characteristics.

---

## 📷 Outputs

The project generates the following thematic maps:

- Study Area (Kerala)
- Digital Elevation Model (DEM)
- Slope Map
- NDVI Map
- LULC Suitability Map
- Flow Accumulation Map
- Drainage Density Map
- Groundwater Potential Map
- Groundwater Potential Zones
- Area Statistics

---

## 📁 Repository Structure

```
Groundwater-Potential-Mapping-Kerala/
│
├── README.md
├── groundwater_mapping.js
├── report/
│   └── Project_Report.pdf
│
├── figures/
│   ├── AOI.png
│   ├── DEM.png
│   ├── Slope.png
│   ├── NDVI.png
│   ├── LULC.png
│   ├── DrainageDensity.png
│   ├── GroundwaterPotential.png
│   ├── GWZones.png
│   └── AreaStatistics.png
│
└── data/
    └── Kerala_District_Boundary.zip
```

---

## 🚀 Future Improvements

- Include rainfall datasets (CHIRPS/IMERG)
- Integrate geology and geomorphology layers
- Apply Analytical Hierarchy Process (AHP) for weight estimation
- Validate results using groundwater well observations
- Develop an interactive Web GIS dashboard

---

## 📚 References

- Google Earth Engine
- Sentinel-2 Surface Reflectance Dataset
- USGS SRTM Digital Elevation Model
- HydroSHEDS
- QGIS Documentation
- NRSC Bhuvan Geoportal

---

## 👨‍💻 Author

**Siyon Peter**

B.Tech in Electrical and Electronics Engineering  
National Institute of Technology Calicut

---

⭐ If you found this project useful, consider giving it a **Star**.
