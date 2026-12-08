# Khuzaima Aziz

**Spatial data scientist and product lead building geospatial AI for climate and infrastructure.**

<img src="assets/sundarbans-landsat.jpg" alt="Landsat 7 image of tidal channels and mangrove forests in the Sundarbans" width="720">

[![Polisense AI](https://img.shields.io/badge/Polisense%20AI-0F766E?style=for-the-badge)](https://polisenseai.com/team)
[![GeoGridLens](https://img.shields.io/badge/GeoGridLens-6D38BD?style=for-the-badge)](https://khuzaimahaziz.github.io/geogridlens/)
[![MEWA white paper](https://img.shields.io/badge/MEWA-A84910?style=for-the-badge)](https://polisenseai.com/products/farmer-early-warning-whitepaper.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-1262B3?style=for-the-badge)](https://www.linkedin.com/in/khuzaima-aziz-7833ba1b4/)

I lead product at Polisense AI and build the pipelines, maps, and analysis tools behind it. My work brings together satellite imagery, terrain, weather, and local records to answer questions like where to capture runoff or which sites are worth a closer look for solar.

## Selected work

- **GeoGridLens · Grid-aware solar siting.** One of four runners-up among 36 submissions to the 2026 GridFM Challenge with GENCO. I built the Alentejo, Portugal, case study using open geodata and neural power-flow screening on a benchmark grid, then cross-checked selected scenarios with an AC solver. [Code](https://github.com/KhuzaimahAziz/geogridlens) · [Walkthrough](https://khuzaimahaziz.github.io/geogridlens/) · [Official challenge results](https://huggingface.co/spaces/gridfm/genco-challenge/discussions/39)
- **MEWA · Climate category winner, 2026 GenAI for Good Challenge.** I was part of the Polisense AI team that built a Bengali-language early weather advisor for farmers in Bangladesh. I contributed geospatial and drought analysis. [Project white paper](https://polisenseai.com/products/farmer-early-warning-whitepaper.pdf) · [ITU–IEEE challenge results](https://www.itu.int/en/ITU-D/ICT-Applications/Pages/Initiatives/ITU_OSPO/Open-Source_AI_for_Public_Services/GenAI-for-Good-Community-Challenge.aspx)
- **Polisense AI · Earth observation workflows.** I built a satellite data catalog and time-series workflows with Google Earth Engine, STAC, and DuckDB, along with terrain, drainage, and interactive 3D mapping tools. I’ve applied them to catchment planning, drought and vegetation monitoring, and renewable-energy screening. [Platform](https://polisenseai.com/)
- **Mining concessions explorer.** I built a Python prototype that turns natural-language questions into spatial queries and interactive maps of mining concessions in Peru. [Code](https://github.com/KhuzaimahAziz/geo_agent)

## Technologies

### Geospatial and Earth observation

![Google Earth Engine](https://img.shields.io/badge/Google%20Earth%20Engine-0F766E?style=flat-square&logo=googleearth&logoColor=white)
![GeoPandas](https://img.shields.io/badge/GeoPandas-0F766E?style=flat-square&logo=geopandas&logoColor=white)
![Rasterio](https://img.shields.io/badge/Rasterio-0F766E?style=flat-square)
![STAC](https://img.shields.io/badge/STAC-0F766E?style=flat-square)
![PostGIS](https://img.shields.io/badge/PostGIS-0F766E?style=flat-square&logo=postgresql&logoColor=white)

### Machine learning and AI

![PyTorch](https://img.shields.io/badge/PyTorch-6D38BD?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-6D38BD?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-6D38BD?style=flat-square&logo=scikitlearn&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-6D38BD?style=flat-square&logo=langgraph&logoColor=white)
![SeisBench](https://img.shields.io/badge/SeisBench-6D38BD?style=flat-square)
![MLflow](https://img.shields.io/badge/MLflow-6D38BD?style=flat-square&logo=mlflow&logoColor=white)

### Data and application engineering

![Python](https://img.shields.io/badge/Python-215DB0?style=flat-square&logo=python&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-215DB0?style=flat-square&logo=duckdb&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-215DB0?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-215DB0?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-215DB0?style=flat-square&logo=typescript&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-215DB0?style=flat-square)

## Research

For my MSc thesis at Leipzig University, with supervision from GFZ, I compared global and locally trained PhaseNet models for picking seismic arrivals from small earthquakes in Western Bohemia and Vogtland. On held-out recordings at a 0.1-second timing tolerance, the local models reached **about 0.82 F1** for both P and S arrivals. The global model reached **0.67 for P and 0.63 for S**. I also evaluated how each model’s picks affected the earthquake catalogs produced with Qseek.

I studied Earth systems and remote sensing at Leipzig University and GIS and space science at the University of Karachi. Before Polisense, I worked on EV charger health at E.ON Group Innovations and on medical computer vision. I’m especially interested in how well models transfer to new regions and how to validate satellite-derived signals against local observations.

<sub>Landsat 7 imagery by Jesse Allen for NASA Earth Observatory. [Sundarbans, Bangladesh](https://science.nasa.gov/earth/earth-observatory/sundarbans-bangladesh-7028/)</sub>
