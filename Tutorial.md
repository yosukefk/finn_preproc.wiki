# Tutorial

Series of sample script to cover expected use cases.

All of main_*.ipynb file is designed so that you change setting in appropriate part of section 1.  The rest of code ideally works without any fix, assuming you are lucky.  

## 1. testOTS_092018 case

Run this small test case.  

Active fire data is included in in sample_datasets directory.  The code downloads MODIS raster automatically for specified year (2017, because 2018 raster data is not available now).  You should be able to run to the end without error, and you will get *.shp file and *.csv file at the end.

## 2. testUSA_012019 case

Next case to try.  Again active fire data is included in sample_datasets directory.  This version of code expects that you have MODIS raster file already imported to database.  We try reusing raster imported for task 1 above.  But it will fail at the last cell of section 2 "Import active fire".  This is expected because what you downloaded with testOTS case is smaller than what testUSA case requires.  

## 3. proc_rst_mod_2017_namonly

To fix the problem above, run this script.  This actually doesn't perform AF processing, only download and import MODIS raster of specific location/period.  Toward the end of Section 1, "Settings for Land Surface Datasets", there is a line that says:

`four_corners = (-160, 10, -60, 50) # LL corner lon, LL corner LAT, UR corner Lon, UR corner Lat)`

Code will download MODIS raster tiles that intersects with the rectangle above.

## 4. testUSA_012019 case again

Now you downloaded more raster, you go back to testUSA case.  Unfortunately it fails again at the same place, because there was one fire detection in the middle of Pacific which is not covered by any of MODIS Land tile.  So we just ignore this error move on to remainder of sections of the notebook.  You will get *.shp and *.csv file at the end.

## 5. proc_rst_FCCSCDL (*to be prepared*)

Example of importing non MODIS land cover raster

## 6 testUSA_FCCSCDL_012019 (*to be prepared*)

Revisit USA case one more time with FCCS raster

## 7. global_2016 case

This annual global processing of lot of lots of point.  It takes a few hours with even a powerful workstation.

