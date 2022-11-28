Welcome to the MOD15-Landsat wiki!

# GEE Random Forest Database Schema

A generic schema based on a number of feature collections is used as a basis for archiving RF classifiers used to predict fAPAR or LAI from Landsat 8 inputs.  To avoid GEE limitations this schema is organized as a number of feature collections (FC) held in the same GEE asset folder.

## Asset Folder
As an example, 'users/rfernand387/modisLandsat' holds the FC for a naive algorithm based on RFs limited to 80,000 calibration samples per biome.

## Biome Types
Each GEE asset folder contains RF predictors for the 10 MODIS LC_Type3 biome types listed here except for LC_type3 = 0 (water)
https://developers.google.com/earth-engine/datasets/catalog/MODIS_006_MCD12Q1#bands
Note that this includes two LC_type3 not actually part of the MODIS algorithm:
 LC_type3 = 9 (Non-Vegetated Lands: at least 60% of area is non-vegetated barren (sand, rock, soil) or permanent snow and ice with less than 10% vegetation.)
 LC_type3 = 10 (Urban and Built-up Lands: at least 30% impervious surface area including building materials, asphalt and vehicles.)

## ParentRF

Each biome type has a parent RF saved as a single feature FC.  e.g. biome1parentRF
This RF has only one tree since it has only a few possible leaf nodes (e.g. 10)  each corresponding to a child RF for that biome.
The output of this RF is a unique string name for each leaf node (it is actually the integer value of fAPAR of LAI scaled by 1000).

## ChildrenRF
Each biome has many (e.g. 10) children RF whose name includes both the biome number and the unique name of the RF.  e.g. biome1childRF40009

## Metadata FC
There is a FC with ancillary metadata attached to a feature corresponding to a biome:

biome: biome number of this features ["1"]
method: algorithm used ["NAIVE"]
response: name of the response variable in the RFs ['LAI']
regressors: names of the regressors in the RFs  ["x1","x2","x3","x4","x5","x6"]
regressorsGEENames: names of the regressors in the RF according to GEE Landsat 8 inputs  [ 'SR_B4', 'SR_B5','SZA','VZA','SAA','VAA'] 
childRFNames: names of the children RF for a given biome ["40009","36223","32304"]
domain: list of numerical values corresponding to the input domain code for the biome [112351, 100321, ...]

#Application of Schema

To use the schema you need to:

1.  Rename your inputs to regressors.
2.  Code your inputs and check if they match onf of the domain entries - if so retrieval is valid domaain.
3.  Cast all RF features as classifiers


 