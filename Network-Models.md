This section describes two common network models used in a travel model:
* [Network Assignment](https://github.com/RSGInc/BKRCast/wiki/Network-Models#network-assignment)
* [Network Skimming](https://github.com/RSGInc/BKRCast/wiki/Network-Models#network-skimming)

# Network Assignment
A network assignment model estimates volume on each link in the transportation system for both highway and transit modes. In addition, the model generates specific performance measures, such as congested speed or travel time on a highway link or the boardings and alightings on a transit route. 

Network assignment is performed separately for each mode (auto and transit) and time period. The model system has four assignment periods, as below:

**Assignment Time Periods**

|Period|Description|Start Time| End Time|Label in Emme|Highway Duration (hr)| Transit Duration (hr)
|:-----|:----|:------|:------|:------|:-----------:|:-----------:|
|AM| AM Peak |6:00 AM| 9:00 AM| 6to9|3|3
|MD|Mid Day |9:00 AM| 3:30 PM| 9to1530|6.5|6.5
|PM|PM Peak |3:30 PM| 6:30 PM| 1530to1830|3|3
|NI|Night |6:30 PM| 6:00 AM| 1830to6|11.5|3.5
*The night period has only 3.5 hours of transit service, till 10:00 PM.

## Highway Assignment
The highway assignment uses an equilibrium procedure to assign vehicle trips to the roadway network for different time periods. This is a user optimal procedure that is based on the assumption that each traveler chooses a route that is the shortest time path. The highway assignment is performed in the Emme software and utilizes the gradient based path analysis.

The multi-class assignment is performed for 21 vehicle classes, developed based on mode and income group:

**Highway Vehicle Classes**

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

|AM | MD | PM | NI|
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
The model system uses Emme to perform a frequency-based transit assignment using optimal strategies and variants. The assignment results are saved in Emme database. The following network results are available:
* Transit times on segments (`timtr`), in minutes. The transit time is the sum of the travel time (given by the transit time function) plus the dwell time at the J-node.
* Transit boardings (`board`) and alightings (`alight`) at I-node of segments.
* Transit volumes on segments (`voltr`).
* Initial boardings (`inboaj`) and final alightings (`fialij`) at nodes.
* Auxiliary transit volumes on links (`volax`).

The transit mode contains five transit sub-modes:

**Transit Sub-modes**

|Sub-mode|Description|
|----|-----------|
|b| Local bus
|p| Express bus
|r| Light rail
|c| Commuter rail
|f| Passenger ferry

# Network Skimming
Network skims are produced by time period in HDF5 format and are stored here: `inputs/[tod].h5`. The files contain both highway and transit skims.

## Highway
For every highway vehicle class, four travel attributes are skimmed: travel time (t), distance (d), cost (c), and generalized cost (g). The table below presents highway skims produced by the model. In the table, a `x` represents availability of the attribute for the vehicle class. For example, for svtl1, three skims are available: travel time (svtl1t), travel distance (svtl1d), and travel cost (svtl1c).

|Mode|Description|Time(t)|Distance(d)|Cost(c)|Generalized Cost(g)|
|------|--------|----|----|-----|------|
|svtl1	 |SOV Toll Income Level 1     |	x|	x|	x|	
|svtl2	 |SOV Toll Income Level 2     |	x|	x|	x|	x|
|svtl3	 |SOV Toll Income Level 3     |	x|	x|	x|	
|svnt1	 |SOV No Toll Income Level 1  |	x|	x|	x|	
|svnt2	 |SOV No Toll Income Level 2  |	x|	x|	x|	
|svnt3	 |SOV No Toll Income Level 3  |	x|	x|	x|	
|h2tl1	 |HOV 2 Toll Income Level 1   |	x|	x|	x|	
|h2tl2	 |HOV 2 Toll Income Level 2   |	x|	x|	x|	
|h2tl3	 |HOV 2 Toll Income Level 3   |	x|	x|	x|	
|h2nt1	 |HOV 2 No Toll Income Level 1|	x|	x|	x|	
|h2nt2	 |HOV 2 No Toll Income Level 2|	x|	x|	x|	
|h2nt3	 |HOV 2 No Toll Income Level 3|	x|	x|	x|	
|h3tl1	 |HOV 3 Toll Income Level 1   |	x|	x|	x|	
|h3tl2	 |HOV 3 Toll Income Level 2   |	x|	x|	x|	
|h3tl3	 |HOV 3 Toll Income Level 3   |	x|	x|	x|	
|h3nt1	 |HOV 3 No Toll Income Level 1|	x|	x|	x|	
|h3nt2	 |HOV 3 No Toll Income Level 2|	x|	x|	x|	
|h3nt3	 |HOV 3 No Toll Income Level 3|	x|	x|	x|	
|lttrk	 |Light Trucks                |	x|	x|	x|	x|
|metrk	 |Medium Trucks               | x|	x|	x|	x|
|hvtrk	 |Heavy Trucks                |	x|	x|	x|	x|

Note:
* Travel time (t) and cost (c) skims are produced for all four time periods
* Distance (d) and generalized cost (g) skims are produced only for AM and PM period

## Transit
Transit skims are produced for all four time periods. The table below presents a list of transit skims produced by the model:

|Skim|Description|
|------|--------|
|ivtwa[sub-mode]*	|in-vehicle time by mode	
|xfrwa	|transfer wait time
|ndbwa	|avg boardings all mode
|iwtwa	|first wait time all modes
|twtwa	|total wait time all modes
|ivtwa	|actual ivts all modes
|mfafarbx |transit fare

*transit sub-modes: local bus(b), express bus (p), commuter rail (c), light rail (r), passenger ferry (f)

## Other
The model also produces travel time skims for bike and walk modes. The skims are produced only for the AM period and are as shown in the table below.

|Skim|Description|
|------|--------|
|biket| bike travel time
|walkt| walk travel time
|mfbkat	|actual aux transit times
|mfbkpt	|	
