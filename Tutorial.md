# Tutorial

Series of sample script to cover expected use cases.

## 1. testOTS_092018 case

Run this small test case.  

You have to download the fire file from the URL specified in the file to specific directory you creates.  I will make that to be automated soon.  The code downloads MODIS raster automatically for specified year (2017, because 2018 raster data is not available now)
https://utexas.box.com/s/6xxax0xa2nqrwc3o9u25gneew8jr54z7
https://utexas.box.com/s/527a3s7vtrh5wh3a07t20zk4fpmv5onq

## 2. testUSA_012019 case

Next try this case.  This version of code expects that you have MODIS raster file already imported to database.  It will fail, becaue what you downloaded with testOTS case is smaller than what testUSA case requires.

## 3. proc_rst_mod_2017_namonly

To fix the problem above, run this script.  This actually doesnt work on AF processing, only download and import MODIS raster of specific location/period.

## 4. testUSA_012019 case again

Now you downloaded more raster, the code should run now.

## 5. proc_rst_FCCSCDL (to be prepared)

Example of importing non MODIS land cover raster

## 6 testUSA_FCCSCDL_012019 (to be prepared)

Revisit USA case one more time with FCCS raster

## 7. global_2016 case

This annual global processing of lot of lots of point.  It takes a few hours with even a powerful workstation.

