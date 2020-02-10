# Bike Model
BKRCast has a separate bike assignment model that uses generalized cost based on multiple attributes that affect likelihood of biking on a roadway. Three important attributes(bike weight) are used in the calculation of bike cost: volume weight, facility weight, and slope weight.  
 
1. volume_wt

AADT Range | [volume_wt](https://github.com/bellevuewa/BKRCast/blob/7fd1d6fd6f489522088cea47c6bf82d0e845d587/input_configuration.py#L268)
-----------|----------
<10k       | 0
10k - 20k  | 0.368
20k - 30k  | 1.40
\>30k      | 7.157

2. facility_wt  
Different facility weights are assigned to bike lanes or trails, categorized by [`@biketype`](https://github.com/bellevuewa/BKRCast/wiki/Networks#biketype). So far the bike model has ability to differentiate three types of facilities, named **premium** (Trail/Separated bike lane), **standard** (bike lane striped, Bike shoulder, and Wider lane/shared shoulder), or **none**. The facility types are saved in `@bkfac`. Be aware that this attribute is only used in DaySim, not in EMME databanks.

`@biketype` | `@bkfac`  | [facility_wt](https://github.com/bellevuewa/BKRCast/blob/7fd1d6fd6f489522088cea47c6bf82d0e845d587/input_configuration.py#L281) 
------------|-----------|--------------
0 | `none`    | 0
1 | `premium` | -0.160
2, 3, 4 | `standard` | -0.108

3. slope_wt  
    Slopes are grouped to three categories and different weights are assigned.  

@upslp range | [slope_wt](https://github.com/bellevuewa/BKRCast/blob/7fd1d6fd6f489522088cea47c6bf82d0e845d587/input_configuration.py#L286)
-------------|----------
<2%     | 0.0
2% - 4% | 0.371
4% - 6% | 1.203
\>6%    | 3.239

Total weight is calculated by adding one and inverse of premium bike coefficient to the sum of the three weights.  
`total_wt = 1 - premium_bike_weight + facility_wt + slope_wt + volume_wt`

Weight calculation results are exported to `bike_attr.csv` for off model analysis. The total weight is exported to an EMME attribute file named `@bkwt.in`.  

## Assignment
Bike volume are assigned to bike network through EMME's extended transit assignment tool.

## Input Files
The input files are saved in `[base_inputs]\bikes` folder.  

|Name|Description|
|----|-----------|
|[bike_counts.csv](https://github.com/bellevuewa/BKRCast/wiki/File-Formats#bike_countscsv)|Bike counts in roadway network
|[emme_attr.in](https://github.com/bellevuewa/BKRCast/wiki/File-Formats#emme_attrin)|Bike attributes in roadway network
|[bkwt.in](https://github.com/bellevuewa/BKRCast/wiki/File-Formats#bkwtin)|Total bike weight for roadway links


## Output Files

Name  |Path|Description
------|----|-----------
bike_volumes.csv |`outputs\`|bike model volumes
bike_attr.csv |`outputs\`|bike weight outputs 

