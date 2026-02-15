# Spatial Converter API

## Project Overview
The Spatial Converter API allows users to upload CSV or GeoJSON files containing spatial data, validate them, and convert them into Shapefile format. This API is designed for GIS students, researchers, and developers who need a simple, reliable, and automated tool for spatial data conversion.

## Features (Version 1)
- Upload CSV or GeoJSON files
- Validate coordinates and geometries
- Convert files to Shapefile
- Download converted files as a ZIP

## Folder Structure
- notebooks/: Jupyter notebooks for testing and experimentation
- src/: Core Python scripts for conversion logic and API endpoints
- media/: Temporary folder for uploaded files
- output/: Stores converted Shapefiles and zipped outputs
- requirements.txt: Python package list
- environment.yml: Conda environment export
- README.md: Project instructions and documentation

## Dependencies
- Python 3.10
- Django
- Django REST Framework
- GeoPandas
- Shapely
- Pandas
- Fiona
- PyProj
- Jupyter

## Setup Instructions
1. Clone or download this repository.
2. Create the conda environment:
   `bash
   conda env create -f environment.yml