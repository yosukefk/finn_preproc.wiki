# Instruction to use QGIS

QGIS is open source GIS software with functionalities similar to ESRI ArcMap.  Although vector data in PostGIS can be accessed through ArcMap, raster dataset in PostGIS is not readily accessible to ArcMap.  With QGIS, both vector and raster datasets are accessible.  Even if your primary GIS tool is ArcMap, QGIS may be useful in order to QA the intermediate data in FINN preprocessors.

Instruction below assumes that you have run Jupyter Notebook for FINN preprocessor and loaded some dataset into the PostGIS database for FINN, and you are going to visualize the data in the database for QA purpose.

## 1. Connect to FINN database

If container for finn is not running, you have to start it first.  Type `docker ps`, and see if `finn` is listed in the last column `NAMES`. 

If `finn` is not listed, you issue command `docker start finn`.  Then `docker ps` again, then `finn` should be listed.

In QGIS "Browser" pane, there is an elephant icon `PostGIS`.  Right click and choose `New Connections...`

## 2. Load vector dataset to QGIS

## 3. Load raster dataset to QGIS

## 4. Other useful tools for QGIS

### 4.1 Base map

### 4.2 Geocoding