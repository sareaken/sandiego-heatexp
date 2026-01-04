# Heat Exposure & Environmental Equity in San Diego County

## Project Overview

Extreme heat is one of the fastest-growing climate risks in Southern California, with disproportionate impacts on vulnerable communities. This project analyzes **land surface temperature (LST)** patterns across **San Diego County** using satellite remote sensing and geospatial analysis to identify spatial heat exposure and explore potential environmental equity implications.

Using **Landsat Collection 2 Level-2 Surface Temperature** data, this analysis quantifies summer surface heat patterns and prepares the foundation for tract-level comparisons with socioeconomic and environmental indicators. The project demonstrates applied skills in **remote sensing, GIS, Python-based spatial analysis, and data-driven environmental assessment**.

---

## Objectives

- Map and visualize summer **land surface temperature (LST)** across San Diego County
- Clean and quality-filter satellite temperature data using official QA masks
- Aggregate surface temperature to **census tract** boundaries for analysis
- Prepare a framework for evaluating **heat exposure inequities** across communities
- Demonstrate professional geospatial workflows suitable for sustainability, climate, and planning roles

---

## Study Area

- **Location:** San Diego County, California  
- **Geographic Scope:** Countywide, with planned census tract-level aggregation  
- **Seasonal Focus:** Summer months (June–August), when heat exposure risk is highest

---

## Data Sources

### Satellite Data
- **Landsat 8/9 Collection 2 Level-2 Surface Temperature**
  - Product: `ST_B10` (Surface Temperature Band)
  - Resolution: 30 meters
  - Provider: U.S. Geological Survey (USGS)
  - Units: Kelvin (converted to °F for interpretation)
- **Quality Assessment Bands**
  - `QA_PIXEL`: Cloud and shadow masking
  - `ST_QA`: Surface temperature retrieval quality flags

### Vector Data (Planned)
- **San Diego County Boundary**
- **U.S. Census Tracts**
  - Source: U.S. Census Bureau (TIGER/Line)

### Demographic & Environmental Data (Planned)
- American Community Survey (ACS)
- Tree canopy / land cover (NLCD)
- Public green space and impervious surface metrics

---

## Methodology

1. **Data Acquisition**
   - Download Landsat Collection 2 Level-2 surface temperature products from USGS EarthExplorer

2. **Preprocessing**
   - Clip satellite rasters to San Diego County boundaries
   - Mask clouds and low-quality pixels using QA bands
   - Convert surface temperature from Kelvin to Fahrenheit

3. **Exploratory Analysis**
   - Generate countywide heat maps
   - Inspect spatial temperature patterns and outliers

4. **Spatial Aggregation (Next Phase)**
   - Compute average summer LST per census tract
   - Join temperature metrics with demographic indicators

5. **Equity Analysis (Next Phase)**
   - Compare heat exposure across income, age, and housing characteristics
   - Identify communities potentially facing disproportionate heat risk

---

## Tools & Technologies

- **Python**
  - geopandas
  - rasterio / rioxarray
  - xarray
  - numpy / pandas
  - matplotlib
- **GIS Concepts**
  - Remote sensing
  - Raster preprocessing
  - Zonal statistics
  - Coordinate reference systems
- **Data Platforms**
  - USGS EarthExplorer
  - U.S. Census Bureau


---

## Author

**Sarah E.**  
Geospatial & Data Analyst  
Focus areas: Environmental sustainability, climate risk, remote sensing, spatial equity
