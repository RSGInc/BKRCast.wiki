This section describes two common network models used in a travel model:
* [Network Assignment]()
* [Network Skimming]()

# Network Assignment
A network assignment model estimates volume on each link in the transportation system for both highway and transit modes. In addition, the model generates specific performance measures, such as congested speed or travel time on a highway link or the boardings and alightings on a transit roue. Network assignment is performed separately for each mode (auto and transit) and time period.

## Highway Assignment
BKRCast has four highway assignment period:

|Period|Label|Duration (hr)|Start Time| End Time|Label in Emme|
|:-----|:----|:------|:------|:------|:-----------|
|AM Peak| AM |3 |6:00 AM| 9:00 AM| 6to9
|Mid Day|MD | 6.5 |9:00 AM| 3:30 PM| 9to1530
|PM Peak|PM | 3 |3:30 PM| 6:30 PM| 1530to1830
|Evening|EV | 11.5 |6:30 PM| 6:00 AM| 1830to6

The highway assignment uses an equilibrium procedure to assign vehicle trips to the roadway network for different time periods. This is a user optimal procedure that is based on the assumption that each traveler chooses a route that is the shortest time path. The highway assignment is performed in the Emme software and utilizes the gradient based path analysis.

The multi-class assignment is performed for 21 vehicle classes, developed based on mode and income group:

|Name|Description|Value-of-Time (unit?)|
|:------|:--------|:------------|
| svtl1	 |SOV Toll Income Level 1	|1200
| svtl2	 |SOV Toll Income Level 2	|2400
| svtl3	 |SOV Toll Income Level 3	|4000
| svnt1	 |SOV No Toll Income Level 1	|1200
| svnt2	 |SOV No Toll Income Level 2	|2400
| svnt3	 |SOV No Toll Income Level 3	|4000
| h2tl1	 |HOV 2 Toll Income Level 1	|2000
| h2tl2	 |HOV 2 Toll Income Level 2	|3000
| h2tl3	 |HOV 2 Toll Income Level 3	|5000
| h2nt1	 |HOV 2 No Toll Income Level 1	|2000
| h2nt2	 |HOV 2 No Toll Income Level 2	|3000
| h2nt3	 |HOV 2 No Toll Income Level 3	|5000
| h3tl1	 |HOV 3 Toll Income Level 1	|2400
| h3tl2	 |HOV 3 Toll Income Level 2	|3500
| h3tl3	 |HOV 3 Toll Income Level 3	|5500
| h3nt1	 |HOV 3 No Toll Income Level 1	|2400
| h3nt2	 |HOV 3 No Toll Income Level 2	|3500
| h3nt3	 |HOV 3 No Toll Income Level 3	|5500
| lttrk	 |Light Trucks	|4000
| metrk	 |Medium Trucks	|4500
| hvtrk	 |Heavy Trucks	|5000

The highway assignment procedure is applied in an iterative fashion, where travel times are updated after each iteration to reflect congestion occurring on the network. These updates to travel time are based on a [volume-delay function](https://github.com/RSGInc/BKRCastInputs/tree/master/inputs/vdfs) for each link. The majority of roads use a derivative of the volume-delay function originally developed by the Bureau of Public Roads (BPR). The free-flow time is based initially on the network data provided for each link and then updated in each iteration to represent the travel time from the last iteration. This process continues until “equilibrium“ is reached, based on achieving one of the following criteria:

* The best relative gap is less than 0.01% (0.001). This is the difference between the current assignment and a perfect equilibrium assignment.
* The normalized gap or trip time difference is less than 0.001. This is the difference between the mean trip time of the current assignment and the mean minimal trip time.

All volume-delay functions use a time period factor (TPF) to convert daily volume to capacity ratios to time period specific ratios. The time period factors used for all modes are as follows:

**Time Period Factors for Highway Assignment**

|AM | MD | PM | EV|
|-------|----|-----|------|
|0.350| 0.184| 0.350| 0.354| 0.255

Turn penalties are included in the trip assignment model to either prohibit certain turn movements or to penalize certain turn movements. Examples of different types of turn penalty functions are listed in Table 69. These are included in the model by identifying specific turn movements by their node numbers, and then coding the penalty function that will apply to
these turn movements. The current model includes turn penalty functions to prohibit turns that cannot be made under “real world” conditions and to prohibit direct access from interchanges to HOV lanes where direct access ramps do not exist. 

**Turn Penalty Functions**

|Penalty Function |Definition |Function |Range of Delay
|-----|------------|----------|------------|
|tp 1| Fixed Delay |Turn Delay = Delay/100 |0.1-1.5
|tp 2| Prohibited Turns| Turn Delay = 0 |0

## Transit Assignment
BKRCast has four transit assignment period:

|Period|Duration (hr)|Start Time| End Time|Label in Emme|
|:-----|:------|:------|:------|:-----------|
|AM | 3 |6:00 AM| 9:00 AM| 6to9
|MD | 6.5 |9:00 AM| 3:30 PM| 9to1530
|PM | 3 |3:30 PM| 6:30 PM| 1530to1830
|EV | 3.5 |6:30 PM| 6:00 AM| 1830to6

The evening period is assumed to have only 3.5 hours of service, till 10:00 PM.

# Network Skimming

## Highway

## Transit
Transit skims comprised of seven measures:

1. In-vehicle travel time
1. Auxiliary travel time for both access and egress combined
1. Total wait time
1. Boarding time for transfers
1. Initial wait time
1. Number of boardings
1. Total transit time