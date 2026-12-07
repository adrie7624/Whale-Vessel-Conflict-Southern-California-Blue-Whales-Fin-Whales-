# Whale-Vessel Conflict Analysis in Southern California

# Overview
This project uses Blue Whale and Fin Whale telemetry data, kernel density estimation (KDE), and spatial overlay analysis to identify areas of potential conflict between whales and commercial vessel routing corridors in Southern California.

The analysis combines wildlife movement data with NOAA vessel routing measures to determine where concentrated whale use overlaps with major shipping routes. The resulting conflict zones highlight areas where the risk of whale-vessel interactions may be elevated.

# Objective
Where are areas of highest potential conflict between Blue and Fin Whale movements and designated commercial vessel routing corridors along the Southern California coast?

# Data
Blue Whale telemetry locations (MOVEBANK)
Fin Whale telemetry locations (MOVEBANK)

Irvine LM, Follett TM, Winsor MH, Mate BR, Palacios DM. 2020. Data from: Study "Blue and fin whales Southern California 2014-2015 - Argos data". Movebank Data Repository. https://doi.org/10.5441/001/1.98f5r6d0

Southern California Vessel Routes (NOAA Marine Cadastre)

https://hub.marinecadastre.gov/pages/vesseltraffic

# Methods
1. Project whale telemetry and vessel corridor data into a common projected coordinate system.
2. Separate Blue Whale and Fin Whale telemetry observations.
3. Generate kernel density estimation (KDE) surfaces for:
   - Blue Whales
   - Fin Whales
   - Combined Whale Observations
4. Reclassify the combined KDE surface using 5 Natural Breaks (Jenks) classes.
5. Extract high-density Whale use areas.
6. Convert high-density raster areas to polygons.
7. Intersect whale-use polygons with vessel routing corridors.
8. Delineate potential whale-vessel conflict zones.

# GIS Techniques Demonstrated
  - Wildlife telemetry analysis
  - Kernel Density Estimation (KDE)
  - Raster reclassification
  - Raster-to-vector conversion
  - Spatial intersection analysis
  - Human-wildlife conflict assessment
  - Conservation GIS

# Key Outputs & Resulting Maps
1. Study Area and Telemetry Locations
   - Displays whale telemetry observations and vessel routing corridors across the Southern California study area.
<img width="3300" height="2550" alt="Study Area Whale Telemetry-Vessel Corridor Map" src="https://github.com/user-attachments/assets/a6f99e37-301a-4116-a7b1-fa2197b74f75" />

2. Blue Whale Space Use Density
   - Kernel density surface illustrating concentrated areas of Blue Whale use.
<img width="3300" height="2550" alt="Blue Whale Kernel Density" src="https://github.com/user-attachments/assets/ea8c3488-edf1-46d5-97c8-4a9e9bbc19c6" />
  
3. Fin Whale Space Use Density
   - Kernel density surface illustrating concentrated areas of Fin Whale use.
<img width="3300" height="2550" alt="Fin Whale Kernel Density" src="https://github.com/user-attachments/assets/cdac0831-690b-492d-9e84-e3d01cb0548f" />
 
4. Combined Space Use Density (Both Blue & Fin Whales)
   - Kernel density surface illustrating concentrated areas of both Blue and Fin Whale use.
<img width="3300" height="2550" alt="Blue Whale   Fin Whale Kernel Density" src="https://github.com/user-attachments/assets/b66427c9-c26b-4f8f-988e-69ea91ac8901" />
  
5. Potential Whale-Vessel Conflict Zones
   - Final analysis identifying areas where high-density whale use overlaps commercial vessel routing corridors.
<img width="3300" height="2550" alt="Whale-Vessel Conflict Zones Southern California Map (All Whales)" src="https://github.com/user-attachments/assets/ca1e63a7-b01a-4cdb-84dd-8ac892f1ab98" />
 
# Software
  - ArcGIS Pro
  - ArcPy
  - Python

# Author
Adrie Hippard

M.S. Geography & Environmental Sustainability (Geospatial Technologies)

University of Oklahoma
