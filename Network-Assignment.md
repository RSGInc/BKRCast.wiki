BKRCast uses EMME to assign traffic (auto, transit, and bike trips) to network. In each time period, 21 OD matrices are assigned to auto network using multiclass . In addition, transit trips and bike trips are also assigned.  

Below is the list of trip tables used in the auto trip assignment.  

Matrix | Name | Description
-------|------|------------
mf1 | svtl1 | SOV Toll Income Level 1
mf2 | svtl2 | SOV Toll Income Level 2
mf3 | svtl3 | SOV Toll Income Level 3
mf4 | svntl1 | SOV No Toll Income Level 1
mf5 | svntl2 | SOV No Toll Income Level 2
mf6 | svntl3 | SOV No Toll Income Level 3
mf7 | h2tl1 | HOV2 Toll Income Level 1
mf8 | h2tl2 | HOV2 Toll Income Level 2
mf9 | h2tl3 | HOV2 Toll Income Level 3
mf10 | h2ntl1 | HOV2 No Toll Income Level 1
mf11 | h2ntl2 | HOV2 No Toll Income Level 2
mf12 | h2ntl3 | HOV2 No Toll Income Level 3
mf13 | h3tl1 | HOV3+ Toll Income Level 1
mf14 | h3tl2 | HOV3+ Toll Income Level 2
mf15 | h3tl3 | HOV3+ Toll Income Level 3
mf16 | h3ntl1 | HOV3+ No Toll Income Level 1
mf17 | h3ntl2 | HOV3+ No Toll Income Level 2
mf18 | h3ntl3 | HOV3+ No Toll Income Level 3
mf19 | lttrk | Light Truck
mf20 | metrk | Medium Truck
mf21 | hvtrk | heavy Truck
mf22 | walk | Walk Trips
mf23 | bike | Bike Trips
mf24 | trnst | Transit Trips

Value of time can be found [here](https://github.com/psrc/soundcast/wiki/Network#highway-assignment).  

