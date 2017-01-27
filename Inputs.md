The table below lists the directories and files in the inputs folder.

|Name|Type|Description|
|:----|:----|:-----------|
|**Network**|
|networks|Directory|network inputs|
|vdfs|Directory|volume-delay functions|
|Fares|Directory|transit fare files|
|tolls|Directory|toll inputs|
|**Land Use**|
|landuse|Directory|land use inputs|
|2014|Directory|land use and skim inputs for 2014 scenario|
|accessibility|Directory|parcel accessibility (buffer) inputs|
|parcel_buffer|Directory|inputs for parcel buffering|
|lu_type.csv|File|land use type definitions|
|**DaySim**|
|coefficients|Directory|daysim coefficient files|
|shadow_pricing|Directory|starting shadow prices|
|bkr_roster.csv|File|daysim roster file|
|bkr_roster_more_no_toll.csv|File|DaySim impedance roster file|
|bkr_worker_ixxifractions.dat|File|zone-based shares of workers who are in-commuting and out-commuting| 
|bkr-roster.combinations.csv|File|input for mode/path-type combinations in DaySim|
|buffered_parcels.dat|File|buffered parcel file|
|hh_and_persons.h5|File|synthetic population|
|TAZIndex.txt|File|zone index file|
|p_r_nodes.csv|File|park and ride locations|
|node_index_2014.txt|File|node index file|
|node_to_node_distance_2014.h5|File|node to node shortest distances|
|parcel_nodes_2014.txt|File|
|TAZ_District_CrossWalk.csv|File|zone to district correspondence|
|taz_sample_rate.txt|File|zone sampling rate - intermediate output?|
|**Auxiliary Models**|
|supplemental|Directory|supplemental model inputs|
|bikes|Directory|bike model inputs|
|trucks|Directory|truck model inputs|
|4k|Directory|
|etc|Directory|
|**Skim And Assignment**|
|IntraZonals|Directory|input files for intra-zonal travel time calculations|
|skim_params|Directory|parameter settings for skimming and assignment|
|daysim_outputs_seed_trips.h5|File|DaySim seed trips for initial assignment|
|skim_flags.csv|File|
|**Validation**|
|observed|Directory|observed highway counts|
|corridors|Directory|corridor definition files for validation purposes (needed?)|
|observed_screenline_volumes.json|File|
|observed_travel_times.json|File|
|ObservedBoardings.xlsx|File|observed transit boardings|
|ObservedTravelTimes.xlsx|File|observed transit travel times|
|TAZ_TAD_County.csv|File|
|parking_gz.csv|File|
|screenline_dict.json|File|
|transit_agency_dict.json|File|transi agencies dictionary|
|transit_counts.csv|File|transit counts|
|transit_stops.csv|File|transit stops|
|TransitRouteKey.xlsx|File|
|worker_jobs.csv|File|

## DaySim

### buffered_parcels.dat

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
