# Bike Model
BKRCast has a separate bike assignment model that uses generalized cost based on multiple attributes that affect likelihood of biking on a roadway. Three important attributes are used in the calculation of bike cost (bike weight): 
1. Total vehicles on the roadway
1. Bike facility `@bkfac` - premium (Trail/Separated bike lane), standard (bike lane striped, Bike shoulder, and Wider lane/shared shoulder), or none
1. Elevation gain (up slope) on the roadway  
    Slopes are grouped to three categories and different weights are assigned.  

@upslp range | Weight
-------------|----------
2% - 4% | 0.371
4% - 6% | 1.203
\>6%     | 3.239

The weights ([roadway volume factor](https://github.com/bellevuewa/BKRCast/blob/7fd1d6fd6f489522088cea47c6bf82d0e845d587/input_configuration.py#L268), [facility factor](https://github.com/bellevuewa/BKRCast/blob/7fd1d6fd6f489522088cea47c6bf82d0e845d587/input_configuration.py#L281), [slope factors](https://github.com/bellevuewa/BKRCast/blob/7fd1d6fd6f489522088cea47c6bf82d0e845d587/input_configuration.py#L286))  for the above attributes are user-defined. Based on the weights for the three attributes, a total weight for biking on a link is calculated. This total weight is then used to assign bike trips on the network. After the assignment , bike skims are also generated based on the total weight.

The input files are saved in `[base_inputs]\bikes` folder.  

|Name|Description|
|----|-----------|
|bike_counts.csv|Bike counts in roadway network in format: inode, jnode, bike facility class, count
|emme_attr.in|Bike attributes in roadway network in format: inode, jnode, bike facility class, slope
|bkwt.in|Intermediate output with bike weights for roadway links in format: inode, jnode, bike weight
