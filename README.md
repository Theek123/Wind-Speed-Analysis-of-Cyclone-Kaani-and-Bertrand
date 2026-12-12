# Introduction

Tropical cyclones are among the most significant atmospheric hazards affecting coastal regions and island nations. Their associated wind fields play an important role in atmospheric circulation, storm development, and potential environmental impacts.

This project examines the spatial distribution and circulation patterns of two tropical weather systems over the Indian Ocean:

**Cyclone Bertrand – A tropical cyclone in the Southern Hemisphere.**

**Cyclone Kaani – A tropical system associated with a deep depression near the equatorial Indian Ocean.**

Using NOAA/NCEP Global Forecast System (GFS) data, the project investigates the spatial variation of 10-metre wind speed and direction across the study region.

The analysis combines numerical weather prediction data, geospatial processing, and scientific visualization using R to explore regional atmospheric circulation and the wind-field structure associated with the two systems.

## Why This Project Matters

Enhances understanding of tropical cyclone wind-field structures and atmospheric circulation.

Visualizes the spatial distribution of wind speed and direction across the Indian Ocean.

Demonstrates the application of geospatial programming in meteorological analysis.

Provides insights into the contrasting circulation patterns of tropical weather systems.

Highlights the potential of open-source tools for atmospheric and environmental research.

---

# Study Area

The study covers a regional section of the Indian Ocean, encompassing the tropical and subtropical areas associated with Cyclone Bertrand and Cyclone Kaani.

## Geographical extent:

**Longitude: 44.875°E – 105.125°E**

**Latitude: 25.125°S – 20.125°N**

The selected geographical extent captures the two weather systems and their surrounding atmospheric circulation patterns, allowing regional and detailed examination of their wind fields.

---

# Data Sources

## NOAA Global Forecast System (GFS)

The primary dataset used in this project is the NOAA/NCEP Global Forecast System (GFS), a numerical weather prediction model providing gridded atmospheric forecast variables.

The analysis utilizes 10-metre zonal and meridional wind components to investigate the spatial distribution of wind speed and direction.

### Dataset Specifications

| Parameter | Description |
|---|---|
| Data source | NOAA/NCEP GFS |
| Spatial resolution | 0.25° |
| Data format | GRIB2 |
| Wind components | UGRD and VGRD |
| Measurement height | 10 metres above ground |
| Forecast initialization | 7 December 2026, 00:00 UTC |
| Forecast interval | 3 hours |
| Forecast period | 000–054 hours |
| Total forecast frames processed | 19 |


## Meteorological Information

Reported cyclone centre positions and classifications were incorporated as supplementary reference information to contextualize the forecast wind fields.

These reference positions were obtained from meteorological reporting and are independent of the GFS-derived wind calculations.

---

# Methodology

## 1. Data Acquisition and Processing

- Retrieved 0.25° spatial resolution GFS GRIB2 forecast files.
- Extracted 10-metre zonal (U) and meridional (V) wind components.
- Processed forecast periods from 000 to 054 hours at three-hour intervals.
- Selected the geographical extent covering both weather systems.
- Prepared the gridded meteorological data for spatial analysis and visualization.

## 2. Wind Speed and Direction Calculation

Wind speed was calculated using the horizontal wind components:

**Wind Speed:**

$$
V = \sqrt{U^2 + V^2}
$$

Where:

- U = Zonal wind component (east-west).
- V = Meridional wind component (north-south).

Wind speed values were converted from metres per second (m/s) to kilometres per hour (km/h).

Wind direction was derived from the U and V components using meteorological direction conventions.

## 3. Spatial Analysis

- Processed gridded meteorological variables using R.
- Extracted wind information across the selected geographical extent.
- Organized the forecast data into a consistent spatial structure.
- Examined regional variations in wind speed and circulation patterns.
- Prepared spatial datasets for scientific visualization.

## 4. Wind Field Visualization

The wind fields were visualized using two complementary approaches:

- **Wind-speed visualization:** A continuous colour gradient representing the spatial distribution and intensity of 10-metre wind speed.
- **Streamline visualization:** Streamlines representing the direction and circulation of horizontal wind fields.

Reported cyclone centre positions and meteorological classifications were incorporated as reference markers to facilitate the interpretation of the spatial wind patterns.

---

# Key Visualizations and Findings

## 1. Regional Wind Circulation – Indian Ocean

![Regional Wind Circulation](Cyclones.png)
*Regional distribution of 10-metre wind speed and atmospheric circulation across the Indian Ocean, highlighting the deep depression near the equatorial region and Cyclone Bertrand in the Southern Hemisphere.*

**Spatial Observations:**

- The regional wind field illustrates two distinct circulation systems within the selected Indian Ocean domain.
- The northern system, labelled as a deep depression, exhibits a broad cyclonic circulation pattern near the equatorial Indian Ocean.
- Cyclone Bertrand, located in the Southern Hemisphere, displays a more concentrated circulation structure with stronger wind-speed values near its central region.
- The contrasting circulation patterns demonstrate the spatial variability of atmospheric wind fields across different parts of the Indian Ocean.

## 2. Detailed Wind Field Analysis – Cyclone Bertrand

![Cyclone Bertrand Wind Field](Cyclone_Bertrand.png)
*Detailed visualization of 10-metre wind speed and circulation patterns associated with Cyclone Bertrand.*

**Spatial Observations:**

- The detailed visualization reveals a well-defined cyclonic circulation structure around the central region of Bertrand.
- Higher wind-speed values, represented by orange and yellow shades, are concentrated near the inner circulation region.
- Lower wind-speed values, represented by darker purple shades, are more prominent across the outer circulation.
- The streamlines illustrate the rotational movement of the surrounding wind field and the spatial variation in circulation intensity.
- The relatively low-wind region near the centre contrasts with the surrounding areas of stronger winds, illustrating the spatial structure of the cyclone's wind field.

Together, these visualizations provide complementary perspectives on regional atmospheric circulation and the detailed wind-field structure of Cyclone Bertrand.

---

# Technologies and Tools

| Technology | Application |
|---|---|
| R | Meteorological data processing and visualization |
| terra | Raster and gridded data processing |
| sf | Spatial data handling |
| ggplot2 | Scientific cartographic visualization |
| metR | Meteorological visualization and streamlines |
| NOAA/NCEP GFS | Atmospheric forecast data |
| GRIB2 | Meteorological data format |

---

# Conclusion

This project demonstrates the application of geospatial programming and meteorological data analysis in visualizing tropical cyclone wind fields over the Indian Ocean.

By integrating numerical weather prediction data, wind-speed calculations, spatial processing, and scientific cartography, the analysis provides insights into regional atmospheric circulation and the spatial structure of tropical cyclone wind fields.

The regional visualization highlights the contrasting circulation patterns of the two weather systems, while the detailed analysis of Cyclone Bertrand provides a closer examination of wind-speed distribution and rotational circulation.

Overall, the project demonstrates the value of combining open-source geospatial technologies and meteorological datasets to investigate atmospheric processes and support environmental research.

---

# Skills Gained

- Meteorological data processing and interpretation.
- GRIB2 data handling and extraction.
- Raster and gridded data processing using R.
- Wind-speed and direction calculations.
- Atmospheric circulation and wind-field analysis.
- Scientific cartography and geospatial visualization.
- R-based environmental and meteorological data analysis.

---

**Author:**  
Theekshana Pathirana
---
BSc (Hons) Geographical Information Science






