The table below lists the directories and files in `inputs` folder under the master model directory.

|Name|Type|Description|
|:----|:----|:-----------|
|**Network**|
|[networks](https://github.com/RSGInc/BKRCast/wiki/Inputs#networks)|Directory|Network inputs|
|[vdfs](https://github.com/RSGInc/BKRCast/wiki/Inputs#vdfs)|Directory|Volume-delay functions|
|[Fares](https://github.com/RSGInc/BKRCast/wiki/Inputs#fares)|Directory|Transit fare files|
|[tolls](https://github.com/RSGInc/BKRCast/wiki/Inputs#tolls)|Directory|Toll inputs|
|**Land Use**|
|[accessibility](https://github.com/RSGInc/BKRCast/wiki/Inputs#accessibility)|Directory|Parcel accessibility (buffer) inputs|
|[parcel_buffer](https://github.com/RSGInc/BKRCast/wiki/Inputs#parcel_buffer)|Directory|Inputs for parcel buffering|
|[2014](https://github.com/RSGInc/BKRCast/wiki/Inputs#2014)|Directory|Land use and skim inputs for 2014 scenario|
|[lu_type.csv](https://github.com/RSGInc/BKRCast/wiki/Inputs#lu_typecsv)|File|Land use type definitions|
|**DaySim**|
|[coefficients](https://github.com/RSGInc/BKRCast/wiki/Inputs#coefficients)|Directory|DaySim coefficient files|
|[shadow_pricing](https://github.com/RSGInc/BKRCast/wiki/Inputs#shadow-pricing)|Directory|starting shadow prices|
|bkr_roster.csv|File|DaySim roster file|
|[bkr_roster_more_no_toll.csv](https://github.com/RSGInc/BKRCast/wiki/Inputs#daysim-roster-file-bkr_roster_more_no_tollcsv)|File|DaySim impedance roster file|
|[bkr_worker_ixxifractions.dat](https://github.com/RSGInc/BKRCast/wiki/Inputs#ixxi-worker-fractions-bkr_worker_ixxifractionsdat)|File|Zone-based shares of workers who are in-commuting and out-commuting| 
|[bkr-roster.combinations.csv](https://github.com/RSGInc/BKRCast/wiki/Inputs#daysim-roster-combinations-file-bkr-rostercombinationscsv)|File|Input for mode/path-type combinations in DaySim|
|[buffered_parcels.dat](https://github.com/RSGInc/BKRCast/wiki/Inputs#buffered-parcel-file-buffered_parcelsdat)|File|Buffered parcel file|
|[hh_and_persons.h5](https://github.com/RSGInc/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5)|File|Synthetic population|
|[TAZIndex.txt](https://github.com/RSGInc/BKRCast/wiki/Inputs#zone-file-tazindextxt)|File|Zone index file|
|[p_r_nodes.csv](https://github.com/RSGInc/BKRCast/wiki/Inputs#park-and-ride-nodes-p_r_nodescsv)|File|Park and ride locations|
|[node_index_2014.txt](https://github.com/RSGInc/BKRCast/wiki/Inputs#node-index-file-node_index_2014txt)|File|Node index file|
|[node_to_node_distance_2014.h5](https://github.com/RSGInc/BKRCast/wiki/Inputs#node-to-node-distance-file-node_to_node_distance_2014h5)|File|Node to node shortest distances|
|[parcel_nodes_2014.txt](https://github.com/RSGInc/BKRCast/wiki/Inputs#parcel-to-nodes-file-parcel_nodes_2014txt)|File|Nearest all-street nodes for parcels|
|[TAZ_District_CrossWalk.csv](https://github.com/RSGInc/BKRCast/wiki/Inputs#zone-to-district-correspondence-taz_district_crosswalkcsv)|File|Zone to district correspondence|
|[taz_sample_rate.txt](https://github.com/RSGInc/BKRCast/wiki/Inputs#zone-popsampler-rate-taz_sample_ratetxt)|File|Zone sampling rate - intermediate output?|
|**Auxiliary Models**|
|[supplemental](https://github.com/RSGInc/BKRCast/wiki/Inputs#supplemental)|Directory|Supplemental model inputs|
|[bikes](https://github.com/RSGInc/BKRCast/wiki/Inputs#bikes)|Directory|Bike model inputs|
|[trucks](https://github.com/RSGInc/BKRCast/wiki/Inputs#trucks)|Directory|Truck model inputs|
|[4k](https://github.com/RSGInc/BKRCast/wiki/Inputs#4k)|Directory|Truck model inputs based on estimates from trip-based 4k model
|[etc](https://github.com/RSGInc/BKRCast/wiki/Inputs#etc)|Directory|Other inputs - sees trips and household survey file
|**Skim And Assignment**|
|[IntraZonals](https://github.com/RSGInc/BKRCast/wiki/Inputs#intrazonals)|Directory|Input files for intra-zonal travel time calculations|
|[skim_params](https://github.com/RSGInc/BKRCast/wiki/Inputs#skim_params)|Directory|Parameter settings for skimming and assignment|
|[daysim_outputs_seed_trips.h5](https://github.com/RSGInc/BKRCast/wiki/Inputs#daysim_outputs_seed_tripsh5)|File|DaySim seed trips for initial assignment|
|[skim_flags.csv](https://github.com/RSGInc/BKRCast/wiki/Inputs#skim_flagscsv)|File|
|**Validation**|
|observed|Directory|Observed highway counts|
|corridors|Directory|Corridor definition files for validation purposes (needed?)|
|observed_screenline_volumes.json|File|
|observed_travel_times.json|File|
|ObservedBoardings.xlsx|File|Observed transit boardings|
|ObservedTravelTimes.xlsx|File|Observed transit travel times|
|TAZ_TAD_County.csv|File|
|parking_gz.csv|File|
|screenline_dict.json|File|
|transit_agency_dict.json|File|Transit agencies dictionary|
|transit_counts.csv|File|Transit counts|
|transit_stops.csv|File|Transit stops|
|TransitRouteKey.xlsx|File|
|worker_jobs.csv|File|

## Network

### networks
The directory contains network related inputs, as below:

|Name|Type| Description|
|:----|:-----|:----|
|[tod]_roadway.in|File|roadway network file by time of day (tod): am, md, pm, ni
|[tod]_transit.in|File|transit network file by time of day (tod): am, md, pm, ni
|[tod]_turns.in|File|turns network file by time of day (tod): am, md, pm, ni
|vehicles.txt|File|List of transit vehicles and characteristics
|modes.txt|File|List of modes and their characteristics
|sc_headways.csv|File|Transit headways by route and time period
|rdly|Directory|contains `[tod]_rdly.txt` files - road delays by time of day (tod): am, md, pm, ni
|fixes|Directory|contains a sub-directory `ferries` that contains `[tod]_roadway.in` files - roadway network changes for ferries by time of day (tod): am, md, pm, ni

### vdfs
This directory contains text files by time period describing volume-delay functions (vdfs) for both roadway and transit assignments, as below.

|File|Description|
|:----|:------|
|vdfs6to9.txt|volume-delay functions for AM period (6am to 9am)
|vdfs9to1530.txt|volume-delay functions for MD period (9am to 3:30pm)
|vdfs1530to1830.txt|volume-delay functions for PM period (3:30pm to 6:30pm)
|vdfs1830to6.txt|volume-delay functions for NI period (6:30pm to 6am)

### fares
This directory contains inputs files providing transit fares by transit zones, as below. 

|File|Description|
|:----|:------|
|am_fares_farebox.in| AM off-peak farebox fares (2010 dollars). The structure of the file: origin zone, destination zone, fare($)
|md_fares_farebox.in| MD off-peak farebox fares (2010 dollars). The structure of the file: origin zone, destination zone, fare($)
|am_fares_monthly_pass.in| AM peak monthly pass cost (2010 dollars). The structure of the file: origin zone, destination zone, pass cost($)
|md_fares_monthly_pass.in| MD off-peak monthly pass cost (2010 dollars). The structure of the file: origin zone, destination zone, pass cost($)
|transit_fare_zones.grt| Transit fare zones: gt1(seattle ride free), gt2 (seattle), gt3 (king county), gt4 (everett transit), gt5 (snohomish county), gt6 (pierce county), gt7 (kitsap county), gt8 (kitsap - walk to ferry)

### tolls
This directory contains input files providing cost (tolls or fare) to use roadway system including ferries, as below.

|File|Description|
|:----|:------|
|[tod]_roadway_tolls.in| Roadway tolls by time of day (tod): am, md, pm, ni. The files do not have a header and structured in the following format: fromnode, tonode, sov toll, hov2 toll, hov3 toll, light truck toll, medium truck toll, heavy truck toll.
|ferry_vehicle_fares.in|Fare for vehicles on ferry. The file does not have a header and structured in the following format: fromnode, tonode, sov fare, hov2 fare, hov3 fare, light truck fare, medium truck fare, heavy truck fare.
|bridge_ferry_flags.in| Bridge and ferry flags (not being used?)

## Land Use

### 2014
This directory contains land use and seed skim inputs for 2014 scenario. In the beginning of a model run, these inputs are copied to appropriate directories. The directory contains two sub-directories:
* landuse
* seed_skims

The `landuse` sub-directory contains files for accessibility calculations, as below:

|File|Description|
|:----|:----|
|daily_parking_costs.csv|Daily parking cost in format: ensemble, avg. daily cost
|hourly_parking_costs.csv|Hourly parking cost in format: ensemble, avg. hourly cost
|hh_and_persons.h5|Sythetic population in HDF5 format. The file contains `Household` and `Person` data.
|distribute_jblm_jobs.csv|format: parcel_id, taz, employment, x_coord (feet), y_coord (feet)
|parcels_urbansum.txt|Input parcel file with landuse data
|parcels_military.csv|Military parcel employment in format: parcel_id, taz, employment, x_coord (feet), y_coord (feet)

The `seed_skims` sub-directory contains seed skims for four time periods, as below:

|File|Description|
|:----|:----|
|6to9.h5|Skims for AM period (6am to 9am)
|9to1530.h5|Skims for MD period (9am to 3:30pm)
|1530to1830.h5|Skims for AM period (3:30pm to 6:30pm)
|1830to6.h5|Skims for AM period (6:30pm to 6am)

### accessibility
This directory contains input files for parcel accessibility calculations. The accessibility calculations involve generating a buffered parcel file.

|File|Description|
|:----|:----|
|all_streets_links_2014.csv|All street network links in format: from_node, to_node, length
|all_streets_nodes_2014.csv|All street nodes in format: node_id, x_coord (feet), y_coord (feet)
|distribute_jblm_jobs.csv|format: parcel_id, taz, employment, x_coord (feet), y_coord (feet)
|enlisted_personnel.csv| not needed?
|parcels_military.csv|Military parcel employment in format: parcel_id, taz, employment, x_coord (feet), y_coord (feet)
|parcels_urbansum.txt|Input parcel file with landuse data
|PugetSoundNetwork.h5|not needed?
|PugetSoundNetworkAddons.h5|not needed?
|transit_stops_2014.csv|A list of transit stops with sub-mode flags. The file is structured as: light_rail, commuter_rail, brt, ferry, bus, express, x_coord (feet), y_coord (feet)

### parcel_buffer
This directory contains inputs for parcel buffering process. In the beginning of a model run, these inputs are copied to appropriate directories.

|File|Description|
|:----|:----|
|daily_parking_costs.csv|Daily parking cost in format: ensemble, avg. daily cost
|hourly_parking_costs.csv|Hourly parking cost in format: ensemble, avg. hourly cost
|parcels_urbansum.txt|Primary parcel file with land-use data

### lu_type.csv
The file contains land-use type definitions.

|Field|Description|
|:----|:----|
|description|Land-use description
|generic_land_use_type_id|Generic land-use id
|land_use_name|Land-use type
|land_use_type_id|Land-use id
|unit_name|Unit: building_sqft or parcel_sqft

## DaySim

### Buffered Parcel File (buffered_parcels.dat)

This file is ASCII delimited with a header record. `Real>=0` below indicates a non-negative number which does not need to be an integer value.

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|parcelid	|1-9999999	|The parcel ID number.  Values must be unique positive integers, in ascending order. (Gaps are allowed, but not efficient for memory.)
|xcoord_p	|1-999999999	|The x coordinate of the parcel centroid, in integer length units (typically SPF).  
|ycoord_p	|1-999999999	|The y coordinate of the parcel centroid, in integer length units (typically SPF).  
|sqft_p	|0-999999999	|The area of the parcel, in thousands of square length units (typically sqf, does not need to be an integer)
|taz_p	|1-9999999	|The zone that the parcel is in.  Must be a valid zone_id in the “zone” file 
|lutype_p	|0-9999999	|A land use type value. This variable currently has no mandatory use in the DaySim code, so is available for region-specific usage. 
|hh_p	|Real >=0	|The number of households residing on a parcel. 
|stugrad_p	|Real >=0	|The number of grade school (K-8) students enrolled in schools on a parcel 
|stuhgh_p	|Real >=0	|The number of high school (9-12) students enrolled in schools on a parcel.  If this is not available separately, then set to 0 & put the number of K-12 students in stugrd_p
|stuuni_p	|Real >=0	|The number of university/college students enrolled in schools on a parcel.  
|empedu_p	|Real >=0	|The number of educational employees working on a parcel 
|empfoo_p	|Real >=0	|The number of food service employees working on a parcel 
|empgov_p	|Real >=0	|The number of government employees working on a parcel 
|empind_p	|Real >=0	|The number of industrial employees working on a parcel 
|empmed_p	|Real >=0	|The number of medical employees working on a parcel 
|empofc_p	|Real >=0	|The number of (other) office employees working on a parcel 
|empret_p	|Real >=0	|The number of retail employees working on a parcel 
|empsvc_p	|Real >=0	|The number of (other) service employees working on a parcel 
empoth_p	|Real >=0	|The number of other sector employees working on a parcel. Typically contains construction, agriculture, mining. 
|emptot_p	|Real >=0	|The total number of employees working on a parcel. Should equal the sum of the 9 previous fields. 
|parkdy_p	|Real >=0	|The number of paid public off-street parking spaces on a parcel with per day pricing.  (May overlap with parkhr_p if have both types of pricing.)
|parkhr_p	|Real >=0	|The number of paid public off-street parking spaces on a parcel with per hour pricing. (May overlap with parkdy_p if have both types of pricing.)
|ppricdyp	|Real >=0	|The average price of public off-street parking spaces on a parcel with per day pricing. (In cents per day)
|pprichrp	|Real >=0	|The average price of public off-street parking spaces on a parcel with per hour pricing. (In cents per hour)
|hh_1	        |Real >=0	|The number of households residing in buffer 1. 
|stugrad_1	|Real >=0	|The number of grade school (K-8) students enrolled in schools in buffer 1 
|stuhgh_1	|Real >=0	|The number of high school (9-12) students enrolled in schools in buffer 1.  
|stuuni_1	|Real >=0	|The number of university/college students enrolled in schools in buffer 1.  
|empedu_1	|Real >=0	|The number of educational employees working in buffer 1 
|empfoo_1	|Real >=0	|The number of food service employees working in buffer 1 
|empgov_1	|Real >=0	|The number of government employees working in buffer 1 
|empind_1	|Real >=0	|The number of industrial employees working in buffer 1 
|empmed_1	|Real >=0	|The number of medical employees working in buffer 1 
|empofc_1	|Real >=0	|The number of (other) office employees working in buffer 1 
|empret_1	|Real >=0	|The number of retail employees working in buffer 1 
|empsvc_1	|Real >=0	|The number of (other) service employees working in buffer 1 
|empoth_1	|Real >=0	|The number of other sector employees working in buffer 1. 
|emptot_1	|Real >=0	|The total number of employees working in buffer 1. 
|parkdy_1	|Real >=0	|The number of paid public off-street parking spaces in buffer 1 with per day pricing.  
|parkhr_1	|Real >=0	|The number of paid public off-street parking spaces in buffer 1 with per hour pricing. 
|ppricdy1	|Real >=0	|The average price of public off-street parking spaces in buffer 1 with per day pricing. (In cents per day)|
|pprichr1	|Real >=0	|The average price of public off-street parking spaces in buffer 1 with per hour pricing. (In cents per hour)
|nodes1_1	|Real >=0	|The number of intersections with 1 connecting link in buffer 1
|nodes3_1	|Real >=0	|The number of intersections with 3 connecting links in buffer 1
|nodes4_1	|Real >=0	|The number of intersections with 4 or more connecting links in buffer 1
|tstops_1	|Real >=0	|The number of transit stops in buffer 1
|nparks_1	|Real >=0	|The number of public open space areas in buffer 1
|aparks_1	|Real >=0	|The average size of public open space areas in buffer 1 (in square length units)
|hh_2	        |Real >=0	|The number of households residing in buffer 2. 
|stugrad_2	|Real >=0	|The number of grade school (K-8) students enrolled in schools in buffer 2 
|stuhgh_2	|Real >=0	|The number of high school (9-12) students enrolled in schools in buffer 2.  
|stuuni_2	|Real >=0	|The number of university/college students enrolled in schools in buffer 2.  
|empedu_2	|Real >=0	|The number of educational employees working in buffer 2 
|empfoo_2	|Real >=0	|The number of food service employees working in buffer 2 
|empgov_2	|Real >=0	|The number of government employees working in buffer 2 
|empind_2	|Real >=0	|The number of industrial employees working in buffer 2 
|empmed_2	|Real >=0	|The number of medical employees working in buffer 2 
|empofc_2	|Real >=0	|The number of (other) office employees working in buffer 2 
|empret_2	|Real >=0	|The number of retail employees working in buffer 2 
|empsvc_2	|Real >=0	|The number of (other) service employees working in buffer 2 
|empoth_2	|Real >=0	|The number of other sector employees working in buffer 2. 
|emptot_2	|Real >=0	|The total number of employees working in buffer 2. 
|parkdy_2	|Real >=0	|The number of paid public off-street parking spaces in buffer 2 with per day pricing.  
|parkhr_2	|Real >=0	|The number of paid public off-street parking spaces in buffer 2 with per hour pricing. 
|ppricdy2	|Real >=0	|The average price of public off-street parking spaces in buffer 2 with per day pricing. (In cents |per day)
|pprichr2	|Real >=0	|The average price of public off-street parking spaces in buffer 2 with per hour pricing. (In cents per hour)
|nodes1_2	|Real >=0	|The number of intersections with 1 connecting link in buffer 2
|nodes3_2	|Real >=0	|The number of intersections with 3 connecting links in buffer 2
|nodes4_2	|Real >=0	|The number of intersections with 4 or more connecting links in buffer 2
|tstops_2	|Real >=0	|The number of transit stops in buffer 2
|nparks_2	|Real >=0	|The number of public open space areas in buffer 2
|aparks_2	|Real >=0	|The average size of public open space areas in buffer 2 (in square length units)
|dist_lbus	|Real >=0	|The distance to the nearest local bus stop in miles (999 If no stops within 3 miles)
|dist_ebus	|Real >=0	|The distance to the nearest premium bus stop in miles (999 If no stops within 3 miles)
|dist_crt	|Real >=0	|The distance to the nearest commuter rail station in miles (999 If no stops within 3 miles)
|dist_fry	|Real >=0	|The distance to the nearest ferry terminal in miles (999 If no stops within 3 miles)
|dist_lrt	|Real >=0	|The distance to the nearest light rail stop in miles (999 If no stops within 3 miles)
|dist_park	|Real >=0	|The distance to the edge of the nearest public open space area (999 If no areas within 3 miles, or if no open space file supplied)

Relevant DaySim configuration parameters:
* RawParcelPath  (string file name and path)
* RawParcelDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)
* UseShortDistanceNodeToNodeMeasures (set True if node distance files are available)
* UseShortDistanceCircuityMeasures (set True if circuity measures are available on the parcel file. The NodeToNodeMeasures setting takes precedence over this one)
* MaximumBlendingDistance (the maximum distance, in miles, to which the short distance measures are used to adjust zone-to-zone skim-based travel times) 

### Node Index File (node_index_2014.txt)
This file is ASCII delimited with a header record.

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|ANodeID	|1-9999999	|The ANode ID, from the all-streets network. For efficiency, should be a node present in the ParcelNode file. 
|FirstRecord	|1-999999999	|The position in the NodeNodeDistances file for the first record with ANodeID as the A node
|LastRecord	|1-999999999	|The position in the NodeNodeDistances file for the last record with ANodeID as the A node (LastRecord >= FirstRecord)

Relevant DaySim configuration parameters:
* NodeIndexPath  (string file name and path)
* NodeIndexDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)

### Node to Node Distance File (node_to_node_distance_2014.h5)
This file is in HDF5 format.

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|ANodeID	|1-9999999	|The ANode ID, from the all-streets network. For efficiency, should be a node present in the ParcelNode file. 
|BNodeID	|1-9999999	|The BNode ID, from the all-streets network. For efficiency, should be a node present in the ParcelNode file.  The file must be sorted first by ANodeID and then by BNodeID within ANodeID.
|Distance	|1-999999999	|The node-node shortest path distance, in length units (typically feet)  

Relevant DaySim configuration parameters:
* NodeDistancesPath  (string file name and path)
* NodeDistancesDelimiter  (ASCII code, 9=tab, 32=space, 44=comma, 0=binary, HD5 is also possible-need to look at latest settings to see how that is indicated in config file)

### Parcel to Nodes File (parcel_nodes_2014.txt)
This file is ASCII delimited with a header record.

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|parcelid	|1-9999999	|The parcel ID number.  This file must have the same number of records as the raw parcel file, with the parcel IDs in the same order.
|node_id	|1-999999999	|The id of the nearest all-streets network node. This is an integer that does not need to be unique in this file. (Two or more parcels may share the same nearest node.)  

Relevant DaySim configuration parameters:
* RawParcelNodePath  (string file name and path)
* RawParcelNodeDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)


### Park and Ride Nodes (p_r_Nodes.csv)
This file is for park and ride lot/path choice in DaySim. 

The file is an ASCII delimited file with a header record. 

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|Node_ID	|1-9999999	|The park and ride node ID number.  Values must be unique positive integers, in ascending order.
|Zone_ID	|1-9999999	|The zone that the lot is associated in. Must be a zone ID present in the raw Zone file. May be either an internal (destination-eligible zone) or a special park and ride zone, which allows more accurate zone-to-zone skims for park and ride  
|xcoord	        |1–9999999	|The x coordinate of the lot, in integer length units (typically SPF).   
|ycoord	        |1–9999999	|The y coordinate of the lot, in integer length units (typically SPF).   
|capacity	|0–9999999	|The number of parking spaces in the lot. A value of 0 makes the lot unavailable as a choice option, but can be useful for including a lot as a placeholder for future/alternative scenarios   
|cost	        |0–9999999	|The daily parking cost for the lot, in hundredths of monetary units (typically this is cents)  

Relevant DaySim configuration parameters:
* RawParkAndRideNodePath  (string file name and path)
* RawParkAndRidePathDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)
* ShouldReadParkAndRideNodeSkim (if true, DaySim will get park and ride mode LOS from zone-to-zone skims listed in the Roster, rather than using lot/path choice)
* MaximumMilesToDriveToParkAndRide (to save run time, a limit on the drive search radius for partk and ride lot/path choice)
* MaximumRatioDriveToParkAndRdieVersusDriveToDestination (to save run time and avoid illogical lot choices, a limit on the ratio of the drive access distance to park and ride and the drive access distance to the final destination)

### IXXI Worker Fractions (bkr_worker_ixxifractions.dat)
This is a file that DaySim uses for the work location model, to set the percent of workers living in each zone that work outside the region, and the percent of jobs in each zone that are filled by workers living outside the region.  DaySim does not select a usual workplace or simulate internal home-work tours for the I-X fraction of workers, and makes the X-I fraction of jobs unavailable as usual work locations for region residents.  Both fractions tend to be larger towards the edges of modeled regions.

The file is an ASCII delimited file with optional header.

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|Zone_ID	|1-9999999	|The zone ID number.  Values must be unique positive integers, in ascending order. There must be the same number of records in the same order as in the raw Zone file.
|ix_frac	|0.00 – 1.00	|The fraction of workers living in the zone that have a usual work location outside the modeled region (not in a destination-eligible zone)  
|xi_frac	|0.00 – 1.00	|The fraction of jobs in the zone that are filled by workers living outside of the region (not in a destination-eligible zone)  

The relevant DaySim configuration parameters are:
* IxxiPath  (string file name and path)
* IxxiDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)
* IxxiFirstLineIsHeader (if True, DaySim expects a header record)

### Zone File (TAZIndex.txt)
This file indicates to DaySim which zone numbers are valid.  If there are gaps in the zone numbering (unused zone numbers), then this file is used to set up a mapping from the nominal zone numbers to an internal zone numbering that is used to compress the amount of memory used to store zone-to-zone skim matrices in memory.

The file is ASCII delimited with a header record.

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|Zone_ID	|1 – 9999999	|The zone ID number used in the network software that produces skims.  Values must be unique positive integers, in ascending order.
|Zone_ordinal	|1 – 9999999	 |A zone index number internal to DaySim, which is mapped to Zone_id. Values must be unique positive integers in ascending order. Value will generally begin at 1 with no gaps in numbering, although gaps are allowed.  
|Dest_eligible	|0 or 1	|A binary variable indicating whether or not a zone is eligible as a destination in Daysim. Zones that are not eligible as destinations are external zones or special park and ride lot zones. 
|External	|0 – 99	|This variable was originally used as a binary variable to indicate external zones, but was not used in the DaySim code, so it is now used to indicate a District mapping of the zones.  Including a district mapping is optional – only necessary if ODShadowPricing is used, or other region-specific variables that are District-based
|xcoord	|1 – 9999999	|OPTIONAL –only needed if Transit Stop Areas are used for transit skims. The x coordinate of the zone centroid, in integer length units (typically SPF).   
|ycoord	|1 – 9999999	|OPTIONAL –only needed if Transit Stop Areas are used for transit skims. The x coordinate of the zone centroid, in integer length units (typically SPF).   

Relevant DaySim configuration parameters:
* RawZonePath  (string file name and path)
* RawZoneDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)

### Synthetic Population (hh_and_persons.h5)

**Household**

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|hhno	|1 - 9999999	|The household ID number.  Values must be unique positive integers, and should be in ascending order.
|hhsize	|1 – 99	|The number of persons in the household. Must equal the number of person records for the household in the raw person file  
|hhvehs	|0 - 99	|The number of autos in the household. (This could be made optional as input, as it is predicted by DaySim.)
|hhwkrs	|0 – 99	|The number of workers in the household.   (This could be made optional as input, as it is computed by DaySim from the person records.)
|hhftw	|0 – 99	|The number of HH members with person type=full-time worker.   (This could be optional as input, as it is computed by DaySim.)
|hhptw	|0 – 99	|The number of HH members with person type=part-time worker.   (This could be optional as input, as it is computed by DaySim.)
|hhret	|0 – 99	|The number of HH members with person type=retired adult.   (This could be optional as input, as it is computed by DaySim.)
|hhoad	|0 – 99	|The number of HH members with person type=other non-working adult.   (This could be optional as input, as it is computed by DaySim.)
|hhuni	|0 – 99	|The number of HH members with person type=university student.   (This could be optional as input, as it is computed by DaySim.)
|hhhsc	|0 – 99	|The number of HH members with person type=grade school student age 16+.   (This could be optional as input, as it is computed by DaySim.)
|hh515	|0 – 99	|The number of HH members with person type=child age 5-15.   (This could be optional as input, as it is computed by DaySim.)
|hhcu5	|0 – 99	|The number of HH members with person type=child age 0-4.   (This could be optional as input, as it is computed by DaySim.)
|hhincome	|-1  – 9999999	|The household annual income, in integer dollars. (A negative value is interpreted as missing data in DaySim estimation mode.)
|hhownrent	|1 – 9	|Household own versus rent status. (This could be optional as input, as it is not currently used in the DaySim model code.)  
|hhrestype	|1 – 9	|Household residence building type. (This could be optional as input, as it is not currently used in the DaySim model code.)  
|hhparcel	|1 – 9999999	|The ID of the parcel on which the household lives.  Must be a parcel ID found in the raw parcel file.
|hhhtaz	|1 – 9999999	|The ID of the zone in which the household lives.  (This could be optional as input, as the Parcel file has the parcel-zone correspondence.)
|hhexpfac	|Real >= 0	|The expansion factor for the household – a non-negative real number. (Is typically 1.0 in a synthetic population.)
|samptype	|0 - 99	|The type of sample used. (This could be optional as input, as it is not used in the DaySim model code, but can be useful with survey data in model estimation to identify different sample types.)

Relevant DaySim configuration parameters:
* RawHouseholdPath  (string file name and path)
* RawHouseholdDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)

**Person**

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|hhno	|1 - 9999999	|The household ID number.  Values must be unique positive integers, and should be in ascending order. Must be present in the Household file.
|pno	|1 – 99	|The person sequence number within the household. Values must be unique positive integers within a household, and in ascending order from 1 up to “hhsize” on the Household file.  
|pptyp	|1 - 8	|Person type (1= full time worker, 2 =part time worker, 3=non-worker age 65+, 4 = other non-working adult, 5 = university student, 6 = grade school student/child age 16+, 7 = child age 5-15, 8 = child age 0-4. (There could be a switch to make this optional and compute it within DaySim for synthetic populations based on ACS PUMS. For other survey data, the coding and rules may be more variable and better done outside DaySim.)
|pagey	|0 – 99	|Age in years (integer)
|pgend	|1 – 9	|Gender (1=male, 2=female, 9=missing data for estimation)
|pwtyp	|0 - 2	|Worker type (0=non-worker, 1=full time worker, 2=part time worker)
|pwpcl	|-1 - 9999999	|Usual work location parcel ID. -1 for none/missing, otherwise must be a valid parcel ID present in the Parcel file. 
|pwtaz	|-1 - 9999999	|Usual work location zone ID.  (This could be optional as input, as the Parcel file has the parcel-zone correspondence.)  
|pwautime	|-1 - 9999999	|The 1-way peak auto travel time between the residence and usual work parcels (a real number of minutes, -1 if no usual work location. Could be optional as input, used as output for calibration.)
|pwautime	|-1 - 9999999	|The 1-way peak auto travel distance between the residence and usual work parcels (a real number of miles, -1 if no usual work location. Could be optional as input, used as output for calibration.)
|pstyp	|0 - 2	|Worker type (0=non-student, 1=full time student, 2=part time student if known – part-time distinction not used in DaySim code)
|pspcl	|-1 - 9999999	|Usual school location parcel ID. -1 for none/missing, otherwise must be a valid parcel ID present in the Parcel file. 
|pstaz	|-1 - 9999999	|Usual school location zone ID.  (This could be optional as input, as the Parcel file has the parcel-zone correspondence.)  
|psautime	|-1 - 9999999	|The 1-way peak auto travel time between the residence and usual school parcels (a real number of minutes, -1 if no usual school location. Could be optional as input, used as output for calibration.)
|psautime	|-1 - 9999999	|The 1-way peak auto travel distance between the residence and usual school parcels (a real number of miles, -1 if no usual school location. Could be optional as input, used as output for calibration.)
|puwmode	|-1 – 9	|The usual mode used to work. (This is optional, as it is a placeholder for possible models that may be added to DaySim in the future.)
|puwarrp	|-1 – 9	|The usual arrival period at work. (This is optional, as it is a placeholder for possible models that may be added to DaySim in the future.)
|puwdepp	|-1 – 9	|The usual departure period from work. (This is optional, as a placeholder for possible models that may be added to DaySim in the future.)
|ptpass	|0 – 1	|Transit pass ownership (0=no, 1=yes.   This is predicted by DaySim, so could be an optional input in application mode.)
|ppaidprk	|0 – 1	|Worker has to pay to park at work (0=no, 1=yes.   This is predicted by DaySim, so could be an optional input in application mode.)
|pdiary	|0 – 1	|Survey respondent used their diary? (0=no, 1=yes. This is only relevant for survey data in estimation, so could be optional in application mode.)
|pproxy	|0 – 1	|Survey responses by proxy? (1=no, 2=yes, 3=by mail, 9=missing. This is only relevant for survey data in estimation, so could be optional in application mode.)
|psexpfac	|Real >= 0	|The expansion factor for the person – a non-negative real number. (In application mode, this could be optional, since it is set equal to hhexpfac)

Relevant DaySim configuration parameters:
* RawPersonPath  (string file name and path)
* RawPersonDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)

### Zone to District Correspondence (TAZ_District_CrossWalk.csv)
This file is used by popsampler process to identify zones corresponding to a district. Seven districts are identified: BKR, Kitsap, Pierce, Rest of King, Seattle, and Snohomish.

This is a comma-delimited file with a header record.

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|zone_id | 1-1355|Zone id|
|district|'BKR', 'Kitsap', 'Pierce', 'Rest of King', 'Seattle', or 'Snohomish' |District name

### Zone Popsampler Rate (taz_sample_rate.txt)
This file is an intermediate output containing population sample rate for a zone.

This is a tab-delimited file with a header record.

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|zone_id | 1-1355|Zone id|
|sample_rate|0-1 |sample rate|

### DaySim Roster File (bkr_roster_more_no_toll.csv)
The Roster file is a very convenient and flexible way to define which skim matrices are used for all modes/path types and level-of-service (LOS) variables, for all times of day. 

The file is a CSV file with a header record.

|Field	      |Description|
|:------      | :---------|
|#variable	|Skim variable label, as referred to in the DaySim code
|mode	        |Skim mode label, as referred to in the DaySim code and present in the Roster Combinations file (walk, bike, SOV, HOV2, HOV3, transit, park-and-ride, school-bus, or other)
|path-type	|Path type label, as refereed to in the DaySim code, and the mode/path type combination must be TRUE in the Roster Combinations file (full-network, no-tolls, local-bus, light-rail, premium-bus, commuter-rail, or ferry)
|vot-group	|Value of time class, with boundaries set in the properties file. Valid values are very-low, low, medium, high, very-high, or all. 
|start-minute	|First minute for which skim applies, in minutes past midnight
|end-minute	|Last minute for which skim applies, in minutes past midnight (if lower than start-minute, then period spans midnight
|length	|The “zone” system used for the matrix. “maxzone” uses Zone, “transitstop” uses TransitStopArea, “null” just returns a value of 0 instead of reading in a matrix (in which case the “file-type” and “name” columns should also be “null”)|
|File-type	|The format of the file (text-ij, transcad, cibe, emme, visum-binary, hdf5, omx, bin or null)
|name	|The matrix file name (plus the table name for HDF5 or OMX files). The directory path is assumed to be the same as for the Roster file.
|field	|The matrix number on the file for the particular variable. For “text-ij”, it is the column number. For “cube” it is the Cube matrix number.
|transpose	|If TRUE, DaySim will use the transpose of the matrix that is read in. This indicates that the origin and destination zones for the matrix should be “switched” and the transpose used. 
|blend-variable	|This is the variable to use for “short distance blending”. It is only relevant for the walk, bike and auto modes, but not for transit.  In practice, this should always be set as “distance”, which is what the DaySim code assumes.
|blend-path-type	|This is the path type to use for “short distance blending”. If it is set to “null”, then DaySim assumes that the “blend-path-type” is the same as the “path-type” entry on the same row.
|factor	|A factor to be applied to the matrix - e.g. 20 to turn walk distance to time. (If null, factor is 1)
|scaling	|If TRUE, matrix is scaled by 100 before being stored as a 2-byte integer. (BIN matrices are assumed to already be scaled)

### DaySim Roster Combinations File (bkr-roster.combinations.csv)
The roster combinations file is used together with the Roster file, and tells which mode-path type combinations are valid in the Roster file.  A “path type” is essentially a “submode” in DaySim, such as tolled versus non-tolled networks for auto modes or local bus versus light rail (plus optional bus) networks for transit. The file has columns that enumerate the 9 modes used in the current model system (walk, bike, SOV, HOV2, HOV3, transit, park-and-ride, school-bus, and other) and 7 rows that enumerate the path types currently used (full-network, no-tolls, local-bus, light-rail, premium-bus, commuter rail, ferry). The cells are TRUE for valid combinations within DaySim and FALSE otherwise.

Here is an example of the file:

|#	        |walk	|bike	|sov	|hov2	|hov3	|transit |park-and-ride	|school-bus|other|
|---------------|-------|-------|-------|-------|-------|--------|-------|-------|------|
|full-network	|TRUE	|TRUE	|TRUE	|TRUE	|TRUE	|FALSE	 |FALSE	|TRUE	|FALSE
|no-tolls	|FALSE	|FALSE	|TRUE	|TRUE	|TRUE	|FALSE	 |FALSE	|FALSE	|FALSE
|local-bus	|FALSE	|FALSE	|FALSE	|FALSE	|FALSE	|TRUE	 |TRUE	|FALSE	|FALSE
|light-rail	|FALSE	|FALSE	|FALSE	|FALSE	|FALSE	|TRUE	 |TRUE	|FALSE	|FALSE
|premium-bus	|FALSE	|FALSE	|FALSE	|FALSE	|FALSE	|TRUE	 |TRUE	|FALSE	|FALSE
|commuter-rail	|FALSE	|FALSE	|FALSE	|FALSE	|FALSE	|TRUE	 |TRUE	|FALSE	|FALSE
|ferry	        |FALSE	|FALSE	|FALSE	|FALSE	|FALSE	|TRUE	 |TRUE	|FALSE	|FALSE

### Coefficients
This directory contains 23 file providing coefficients for different DaySim models. The coefficient files are in *.F12 format and can be edited by the user for calibration purpose.

Here is a list of coefficient files in the directory:

|Coefficient File| Model|
|----------------|------------|
|[AutoOwnershipModel_psrcper1.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/AutoOwnershipModel_psrcper1.F12)| Auto ownership model
|[EscortTourModeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/EscortTourModeModel.F12)| Escort tour mode model
|[IndividualPersonDayPatternModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/IndividualPersonDayPatternModel.F12)| Individual person day pattern model
|[IntermediateStopGenerationModel_psrcper1.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/IntermediateStopGenerationModel_psrcper1.F12)|Intermediate stop generation model
|[IntermediateStopLocationModel_psrcper1.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/IntermediateStopGenerationModel_psrcper1.F12)| Intermediate stop location model
|[OtherHomeBasedTourModeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/OtherHomeBasedTourModeModel.F12)|Other home based tour mode model
|[OtherHomeBasedTourTimeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/OtherHomeBasedTourTimeModel.F12)|Other home based tour time model
|[OtherTourDestinationModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/OtherTourDestinationModel.F12)|Other tour destination model
|[PayToParkAtWorkplaceModel_psrcper1.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/PayToParkAtWorkplaceModel_psrcper1.F12)|Pay to park at workplace model
|[PersonExactNumberOfToursModel_psrcper1.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/PersonExactNumberOfToursModel_psrcper1.F12)|Person exact number of tours model
|[SchoolLocationModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/SchoolLocationModel.F12)|School location model
|[SchoolTourModeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/SchoolTourModeModel.F12)|School tour mode model
|[SchoolTourTimeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/SchoolTourTimeModel.F12)|Schoo tour time model
|[TransitPassOwnershipModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/TransitPassOwnershipModel.F12)|Transit pass ownership model
|[TripModeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/TripModeModel.F12)|Trip mode model
|[TripTimeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/TripTimeModel.F12)|Trip time model
|[WorkbasedSubtourGenerationCoefficients_SACOG-v1.5.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/WorkbasedSubtourGenerationCoefficients_SACOG-v1.5.F12)|Work-based sub-tour generation model
|[WorkBasedSubtourModeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/WorkBasedSubtourModeModel.F12)|Work-based sub-tour mode model
|[WorkBasedSubtourTimeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/WorkBasedSubtourTimeModel.F12)|Work-based sub-tour time model
|[WorkLocationModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/WorkLocationModel.F12)|Work lcoation model
|[WorkTourDestinationModel_psrcper1.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/WorkTourDestinationModel_psrcper1.F12)|Work tour destination model
|[WorkTourModeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/WorkTourModeModel.F12)|Work tour mode model
|[WorkTourTimeModel.F12](https://github.com/RSGInc/BKRCastInputs/blob/master/inputs/coefficients/WorkTourTimeModel.F12)|Work tour time model

### Shadow Pricing
This directory contains "shadow_pricing.txt" file. The file is used to constrain employment and enrollment in a parcel by it’s actual capacity. This file is used as a starting shadow prices in order to get stable results. Also, having fixed starting shadow prices is helpful in replicating an ABM run with same inputs. The shadow prices are intermediate outputs of a DaySim run. 

## Auxiliary Models

### supplemental
This directory contains inputs used in supplemental models (external, group quarters and special generators).

|Name|Type|Description|
|:----|:----|:-----------|
|distribution|Directory|inputs for supplemental trip distribution (empty)
|generation|Directory|inputs for supplemental trip generation
|trips|Directory|Seed supplemental trips
|gravity_model.json|File|Gravity model coefficients by purpose, used in calculations of friction factors
|inc_college_dict.json|File|
|inc_k12_dict.json|File|
|inc_size_workers_dict.json|File|
|inc_veh_dict.json|File|
|matrix_balancing_spec.json|File|
|mode_dict.json|File|
|purp_tod_dict.json|File|
|time_dict.json|File|

### bikes
This directory contains inputs for bike model.

|Name|Description|
|----|-----------|
|bike_counts.csv|Bike counts in roadway network in format: inode, jnode, bike facility class, count
|emme_attr.in|bike attributes in roadway network in format: inode, jnode, bike facility class, slope
|bkwt.in|Intermediate output with bike weights for roadway links in format: inode, jnode, bike weight

### trucks
This directory contains data and settings for the truck model.

|Name|Description|
|----|-----------|
|tazdata.in|land use variables - households by income, employment, group quarter population, college (full-time) enrollment
|hhemp|Household and employment data
|trucks.in|Zones with industrial use allowed
|district19_ga.ens|zone partions: ga01 (Bellevue), ga02(Kirkland), ga03(Redmond), ga04(Bellevue Fringe), ga05(Kirkland Fringe), ga06(Redmond Fringe), ga07(External), ga08(External Stations), ga09(Park and Ride)
|agshar.in|Agricultural/forestry/fishing employment share in taz
|equipshar.in|Manufacturing (equipment) employment share in taz
|minshar.in|Mining share in taz
|prodshar.in|Manufacturing (products) employment share in taz
|tcushar.in|Transportation/communication/utilities employment share in taz
|whlsshar.in|Wholesale employment share in taz
|const.in|Construction employment in taz
|medium_trucks_ee.in|External-external medium truck trips (2014)
|medium_trucks_ei.in|External-internal medium truck trips (2014)
|medium_trucks_ie.in|Internal-external medium truck trips (2014)
|heavy_trucks_ee.in|External-external heavy truck trips (2014)
|heavy_trucks_ei.in|External-internal heavy truck trips (2014)
|heavy_trucks_ie.in|Internal-external heavy truck trips (2014)
|heavy_trucks_reeb_ee.in|needed?
|heavy_trucks_reeb_ei.in|needed?
|heavy_trucks_reeb_ie.in|needed?
|special_gen_light_trucks.in|Light truck trips to special generators
|special_gen_medium_trucks.in|Medium truck trips to special generators
|special_gen_heavy_trucks.in|Heavy truck trips to special generators
|truck_operating_costs.in|Truck operating cost (cents per mile) by truck type
|matrix_balancing_spec.txt|Matrix balancing specifications for Emme module
|matrix_calc_spec.txt|Matrix calculation specifications for Emme module
|origin_emp_dict.txt|
|parcels_allowable_lu.txt|
|truck_emp_dict.txt|
|truck_gen_calc_dict.txt|
|truck_matrices_dict.txt|
|truck_tod_factor_dict.txt|
|input_skims.txt|

### 4k
This directory contains truck model inputs based on estimates from trip-based 4k model.

|File Name|Description|
|----|------|
|auto.h5|trips by four time periods|

### etc
This directory contains other inputs such as seed trips for DaySim and survey file for daysim outputs validation.

|File Name|Description|
|----|------|
|daysim_output_seed_trips.h5|Seed trips to use in first iteration of DaySim|
|survey.h5|Household travel survey for DaySim estimation validation summaries|

## Skim And Assignment

### IntraZonals
This directory contains files for intra-zonal travel time calculations.

|File Name|Description|
|----|------|
|destination_tt.in|Terminal times (in minutes) destination/attraction trip end
|origin_tt.in|Terminal times (in minutes) origin/production trip end
|taz_acres.in|Zone area in acres

### skim_params
This directory contains settings for skimming and assignment.

|File Name|Description|
|----|------|
|time_of_day.json|
|time_of_day_crosswalk_ab_4k_dictionary.json|
|transit_fare_dictionary.json|
|emme_bank_dimensions.json|
|matrix_balancing_spec.json|
|temp_link_Calculation.json|
|bike_assignment.json|
|bike_network_setup.json|
|bike_skim_setup.json|
|bike_walk_assignment.json|
|bike_walk_matrix_dict.json|
|demand_crosswalk_ab_4k_dictionary.json|
|demand_matrix_dictionary.json|
|extended_transit_assignment.json|
|general_attribute_based_skim.json|
|general_generalized_cost_skim.json|
|general_path_based_assignment.json|
|general_path_based_volume.json|
|intrazonal_dictionary.json|
|link_calculation.json|
|matrix_calc_spec.json|
|matrix_calculation.json|
|node_calculation.json|
|tolls.json|
|transit_line_calculation.json|
|transit_line_definition.json|
|transit_segment_calculation.json|
|transit_skim_aggregate_matrix_names.json|
|transit_skim_setup.json|
|truck_model.json|
|user_classes.json|

### daysim_outputs_seed_trips.h5
This HDF5 format file contains seed trips to use in first iteration of DaySim. The file contains following data:

|Name|Description|
|----|------|
|[Trip](https://github.com/RSGInc/BKRCast/wiki/Outputs#trip-file-_triptsv)|Trips
|[Tour](https://github.com/RSGInc/BKRCast/wiki/Outputs#tour-file-_tourtsv)|Tours
|[Person](https://github.com/RSGInc/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5)|Persons
|[PersonDay](https://github.com/RSGInc/BKRCast/wiki/Outputs#person-day-file-_person_daytsv)|Person day pattern
|[Household](https://github.com/RSGInc/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5)|Households
|[HouseholdDay](https://github.com/RSGInc/BKRCast/wiki/Outputs#household-day-file-_household_daytsv)|Household day pattern

## Validation

