# Instruction to use QGIS

QGIS is open source GIS software with functionalities similar to ESRI ArcMap.  Although vector data in PostGIS can be accessed through ArcMap, raster dataset in PostGIS is not readily accessible to ArcMap.  With QGIS, both vector and raster datasets are accessible.  Even if your primary GIS tool is ArcMap, QGIS may be useful in order to QA the intermediate data in FINN preprocessors.

Instruction below assumes that you have run Jupyter Notebook for FINN preprocessor and loaded some dataset into the PostGIS database for FINN, and you are going to visualize the data in the database for QA purpose.

## 1. Connect to FINN database

If container for finn is not running, you have to start it first.  Type `docker ps`, and see if `finn` is listed in the last column `NAMES`. 

If `finn` is not listed, you issue command `docker start finn`.  Then `docker ps` again, then `finn` should be listed.  Starting QGIS, you will see something like below.

![qgis](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis1.png)

In QGIS "Browser" pane, there is an elephant icon `PostGIS`.  Right click and choose `New Connections...`.  See the image below.  You have to specify `Name` (finn, or however you call it), `Database` (finn).  Click on the `Basic` tab in `Authentication` box, then enter `User name` and `Password` (both finn).

![New connection](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis2.png)

Once you filled all the necessary fields, you press `Test Connection` button.  You should see feedback saying connection is successful.
![Test connection](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis3.png)

## 2. Load vector dataset to QGIS

Now the elephant icon in `Browser` pane can be expanded to access the FINN database.  if you have already run the test case, you should see an icon for `af_testOTS_092018`, and within it you should see 10 items, as shown below.

![vectors](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis4.png)

Each datasets corresponds to processing steps of the preprocessor, as described below.

<table>
<tr>
<td>af_in_1</td>
<td>Import of first AF file</td>
</tr><tr>
<td>af_in_2</td>
<td>Import of second AF file</td>
</tr><tr>
<td>work_pnt.geom_pnt</td>
<td>All points to be processed in one table, low confidence detection eliminated, detection in low latitude region doubled if needed</td>
</tr><tr>
<td>work_pnt.geom_sml</td>
<td>Identical set of data as above but showing assumed square of detection</td>
</tr><tr>
<td>work_lrg</td>
<td>Nearby detections of same day are aggregated into one contiguous burned area</td>
</tr><tr>
<td>work_div</td>
<td>large burned area are broken down to smaller sizes</td>
</tr><tr>
<td>out_modlct_2017</td>
<td>MODIS LCT identified</td>
</tr><tr>
<td>out_modlct_2017_modvcf_2017</td>
<td>MODIS VCF identified</td>
</tr><tr>
<td>out_modlct_2017_modvcf_2017_regnum</td>
<td>Region Number idenentified</td>
</tr>
</table>

The table `out_modlct_2017_modvcf_2017_regnum` is the final results.

Simply dragging the table to canvas loads the polygon feature onto map.

![polygons](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis5.png)

Each polygon is small relative to the extent of area covered, so it is hard to see as polygon.  You can zoom in to see the shape of polygon.

**[TODO]**   Attribute table?

## 3. Load raster dataset to QGIS

Raster dataset from PostGIS database can be loaded with `DB Manager`.  

![DB Manager](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis6.png)

You open the elephant icon (for PostGIS), open `finn` database `raster` schema.  You will see 10 items.

![DB Manager itesms](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis7.png)

Table below describes each dataset.

<table>
<tr>
<td>rst_modlct_2017</td>
<td>The LCT data used for analysis, at the resolution of the data source</td>
</tr><tr>
<td>rst_modvcd_2017</td>
<td>The VCF data used for analysis, at the resolution of the data source</td>
</tr><tr>
<td>rst_regnum</td>
<td>This is the polygon (vector) feature for region number</td>
</tr><tr>
<td>o_32_rst_modlct_2017<br />o_32_rst_modvcf_2017</td>
<td>Coarser resolution version for visualization purpose</td>
</tr><tr>
<td>o_32_rst_modlct_2017<br />o_256_rst_modvcf_2017</td>
<td>Even coarse resolution version</td>
</tr><tr>
<td>skel_rst_modlct_2017<br />skel_rst_modvcf_2017</td>
<td>poygon feature indicating extent of NASA HDF file being imported.  This is to keep track with which tile has already imported</td>
</tr><tr>
<td>wireframe</td>
<td>full set of tiles for MODIS Land products</td>
</tr>
</table>

Unfortunately QGIS is not handling switching between overview raster (raster with o_ ) when map is zoomed in/out.  You have to manually switch the raster to load.  It is recommended that you start with o_32 for continental simulation, or o_256 for global simulation.  Zoom in to fire event of your interest then turn on the fine scaled raster.

Image below shows the map with o32_modlct_2017 tile.

![coarse](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis8.png)

Shade of gray corresponds to values of 1-17 of the IGRP Land cover class which MODIS LCT products specifies.

Somehow some rows/columns has NODATA values and so far we have not identified cause or fix.  Since this is for visualization purpose and the fine resolution data are imported correctly, fixing this problem is not urgent, although it would be better to fix it.

Figure below shows how the fine resolution raster appears.

![fine](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis9.png)

We also provided example color mapping file, `finn_preproc/code_anaconda/modlct.clr`.  The file can be used by changing `property` of the raster dataset (Right click on the raster in `Layers` pane).  Choose `Symbology` tab.  `Render type` box near the top shows `Singleband gray`.  Change it to `Paletted/Unique values`, as shown below.

![palette](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis10.png)

There is a button with `...` in middle right of the dialog.  This allows you to load the color map.  Click the button and navigate to the `modlct.clr` file provided.

![load](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis11.png)

Map should now look like below.

![load](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis12.png)


## 4. Other useful tools for QGIS

### 4.1 Base map

You are likely to need some kind of basemap to tell where this fire is located.  Easiest way to have such reference is to use tiled web map, such as Google Map's background.  In QGIS, such data are called `XYZ Tiles`.  You can search website with `QGIS3 XYZ tile` or something like that (make sure you specify QGIS3, not just QGIS).  Link below is example of showing how to add such tile https://www.spatialbias.com/2018/02/qgis-3.0-xyz-tile-layers/ .   Basically you specify URL to retrieve the tiles for the basemap.  There is a batch python script to import several basemap, http://students.eagle-science.org/python-script-for-qgis-3-0-basemaps/ .  You first open `Python Console` as below.

![zoom in](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis13.png)
![python console](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis14.png)

You then copy entire python script from https://raw.githubusercontent.com/klakar/QGIS_resources/master/collections/Geosupportsystem/python/qgis_basemaps.py this url, and paste in the bottom box, next to `>>> ` prompt.

![python commands](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis15.png)
 
A bunch of base map are loaded under `XYZ Tile` in the browser.  Image below is loading Google Hybrid map.

![Google hybrid](https://github.com/yosukefk/finn_preproc/blob/master/images/deomo_qgis/qgis16.png)


### 4.2 Geocoding


