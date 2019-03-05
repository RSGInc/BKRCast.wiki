This section contains following sub-sections:
- [Region](https://github.com/RSGInc/BKRCast/wiki/Overview#region)
- [Networks](https://github.com/RSGInc/BKRCast/wiki/Overview#networks)
- [Model system](https://github.com/RSGInc/BKRCast/wiki/Overview#model-system)

## Region
BKRCast model region is the same as the PSRC region. However, it includes BKR-specific zone system and networks; this zone system has more zones in the BKR region and fewer zones in rest of the PSRC region. The rest of the PSRC region is called as External BKR. The current zone system contains 1,181 active internal BKR zones, 125 external BKR zones, and 18 external stations. Also, it includes 134 Park-and-Ride locations and 4 special generators. All special generators are located outside of BKR area.  

Eight modes are implemented in BKRCast. They are SOV, HOV2, HOV3+, Transit walk access, Transit auto access, bike, walk, and truck.  

Travel is divided by seven purposes: Work, social, shop, school, personal business, meal, and escort.  



![BKRCast Model Region](images/Region.png)

A zoomed-in view of the BKR region:

![BKR Region](images/region_BKR.png)

## Networks
The BKRCast model contains highway and transit networks. The highway network includes 55,738 links and 22,944 nodes. 

![BKRCast Highway Network](images/Region_HighwayLinks.png)

The transit network represents 625 transit lines with 6,107 stops in the model region.

![BKRCast Transit Netrwork](images/Region_TransitLines.png)

## Model System
The BKRCast model package includes all estimated and calibrated demand models and scripts necessary to assign demand onto road and transit networks. As shown in the figure below, the demand models process land-use, demographics, and network inputs to produce trip tables by user class and time of day. These trips (i.e., "demand") are then assigned to travel networks using INRO's Emme software. If network assignment has not yet reached equilibrium, then cost and time skims are sent back to the DaySim demand models to produce trip tables that incorporate network conditions from the latest model iteration. After the model reaches convergence (specified by the user in the configuration file), it finishes by producing reports summarizing model outputs.

![BKRCast Model Overview](images/model_overview.png)