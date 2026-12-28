Nairobi Urban Heat Island (LST) & Vegetation Cooling Explorer

![Nairobi Urban Heat Island Dashboard Preview](preview.png)

An interactive thermal Remote Sensing and Web GIS dashboard quantifying Land Surface Temperature (LST) and its correlation with urban vegetation (NDVI) across Nairobi County's 17 constituencies using Landsat 8 & 9 (30m) satellite imagery.

Live Demo

Explore the interactive heat map and scatter plot here: https://garisonm.github.io/nairobi-uhi-explorer/

Key Insights & Features

• Thermal Urban Heat Island Mapping: Visualizes mean Q1 2026 surface temperatures (°C) across all 17 constituencies, highlighting cooler green belts (e.g., Lang'ata, Westlands) versus hotter, densely built-up industrial and commercial zones (36.8°C–37.9°C).
• Live NDVI vs. Temperature Scatter Plot: Built-in Chart.js scatter plot demonstrating the strong negative correlation between constituency vegetation density (NDVI) and surface temperature (°C).
• Interactive Constituency Inspector: Hovering over any constituency updates its mean LST, NDVI, and heat anomaly relative to the Nairobi city-wide average.
• Multi-Basemap Toggle: Switch seamlessly between OpenStreetMap Street View and Esri World Imagery satellite view.

Methodology & Tech Stack

1. Thermal & Optical Remote Sensing (Google Earth Engine):
	• Merged Landsat 8 (LC08/C02/T1_L2) and Landsat 9 (LC09/C02/T1_L2) Collection 2 Level 2 surface temperature and surface reflectance imagery for Q1 2026.
	• Applied bitmask cloud and cloud-shadow filtering using the QA_PIXEL band.
	• Converted Thermal Infrared Band 10 (ST_B10) from Kelvin to Celsius (ST_B10 * 0.00341802 + 149.0 - 273.15) and computed optical NDVI (SR_B5 & SR_B4).
	• Extracted zonal mean LST and NDVI per constituency (reduceRegions at 30m resolution) and exported to lightweight GeoJSON.
2. Frontend Web GIS & Data Visualization:
	• Built with HTML5, CSS3, JavaScript (ES6+), Leaflet.js, and Chart.js using dynamic quantile/range color classification and responsive glassmorphic UI design.

Data Sources

• Satellite Imagery: USGS / NASA Landsat 8 & 9 Collection 2 Level 2 (30m Thermal & Optical)
• Administrative Boundaries: Kenya Sub-County / Constituency Boundaries (IEBC / HDX)

Related Project

• Nairobi Greenness & Vegetation Health (NDVI) Explorer — Multi-seasonal Sentinel-2 (10m) dry vs. wet season vegetation analysis.
