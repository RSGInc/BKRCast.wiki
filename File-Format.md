## all_streets_links_2014.csv
Column | Description
-------|--------------
from_node_id | node id (in all street network)
to_node_id   | node id (in all street network)
shape_length | link length

_Location: `base_inputs`\\accessibility_

## all_streets_nodes_2014.csv
Column | Description
-------|--------------
node_id| node id (in all street network)
x      | X coordinate
y      | y coordinate

_Location: `base_inputs`\\accessibility_

## daily_parking_costs.csv

Column | Description
-------|--------------
ENS | EMME ensemble gz
DAY_COST | daily parking cost

_Location: `base_inputs`\\landuse_

## distribute_jblm_jobs.csv

Column | Description
-------|--------------
parcel_id | parcel ID (PSRC_ID)
taz | BKRCast TAZ
employment | number of jobs
x_coord | X coordinate (feet)
y_coord | Y coordinate (feet)

_Location: `base_inputs`\\landuse_

## ferry_vehicle_fares.in
This file does not have a header. Column means its sequence in the file.

Column |EMME Attribute| Description | Value
-------|--------------|-------------|-------
1 | i-node | I node | > 0
2 | j-node | J node | > 0
3 | @toll1 | fare for SOV vehicle | >= 0
4 | @toll2 | fare for HOV2 vehicle | >= 0
5 | @toll3 | fare for HOV3+ vehicle | >= 0
6 | @trkc1 | fare for light truck | >= 0
7 | @trkc2 | fare for medium truck | >= 0
8 | @trkc3 | fare for heavy truck | >= 0

_Location: `base_inputs`\\tolls\\_

## hourly_parking_costs.csv

Column | Description
-------|--------------
ENS | EMME ensemble gz
HR_COST | hourly parking cost

_Location: `base_inputs`\\landuse_

### lu_type.csv
The file contains land-use type definitions:

|Field|Description|
|:----|:----|
|description|Land-use description
|generic_land_use_type_id|Generic land-use ID
|land_use_name|Land-use type
|land_use_type_id|Land-use ID
|unit_name|Unit: building_sqft or parcel_sqft

_Location: inputs\\_

## parcels_military.csv

Column | Description
-------|--------------
parcel_id | parcel ID (PSRC_ID)
taz | BKRCast TAZ
employment | number of jobs
x_coord | X coordinate (feet)
y_coord | Y coordinate (feet)

_Location: `base_inputs`\\landuse_

## p_r_Nodes.csv

Field	        |Valid Values	|Description
------        | --------------| ---------
Node_ID	|1-9999999	|The park-and-ride node ID number; values must be unique positive integers, in ascending order
Zone_ID	|1-9999999	|The zone that the lot is associated in; must be a zone ID present in the raw zone file; may be either an internal (destination-eligible zone) or a special park-and-ride zone that allows more accurate zone-to-zone skims for park and ride  
xcoord	        |1–9999999	|The x coordinate of the lot, in integer-length units (typically SPF)   
ycoord	        |1–9999999	|The y coordinate of the lot, in integer-length units (typically SPF)   
capacity	|0–9999999	|The number of parking spaces in the lot. A value of 0 makes the lot unavailable as a choice option, but can be useful for including a lot as a placeholder for future/alternative scenarios   
cost	        |0–9999999	|The daily parking cost for the lot, in hundredths of monetary units (typically this is cents)  

_Location: `base_inputs`\\pnr_  

## Synthetic Population (hh_and_persons.h5)
**Household**

Field	        |Valid Values	|Description
------        | :--------------:| :---------
hhno	|1 - 9999999	|The household ID number; values must be unique positive integers and should be in ascending order
hhsize	|1 – 99	|The number of persons in the household; must equal the number of person records for the household in the raw person file  
hhvehs	|0 - 99	|The number of autos in the household; this could be made optional as input, as it is computed by DaySim
hhwkrs	|0 – 99	|The number of workers in the household; this could be made optional as input, as it is computed by DaySim from the person records
hhftw	|0 – 99	|The number of HH members with person type=full-time worker; this could be made optional as input, as it is computed by DaySim
hhptw	|0 – 99	|The number of HH members with person type=part-time worker; this could be made optional as input, as it is computed by DaySim
hhret	|0 – 99	|The number of HH members with person type=retired adult; this could be made optional as input, as it is computed by DaySim
hhoad	|0 – 99	|The number of HH members with person type=other non-working adult; this could be made optional as input, as it is computed by DaySim
hhuni	|0 – 99	|The number of HH members with person type=university student; this could be made optional as input, as it is computed by DaySim
hhhsc	|0 – 99	|The number of HH members with person type=grade school student age 16+; this could be made optional as input, as it is computed by DaySim
hh515	|0 – 99	|The number of HH members with person type=child age 5-15; this could be made optional as input, as it is computed by DaySim
hhcu5	|0 – 99	|The number of HH members with person type=child age 0-4; this could be made optional as input, as it is computed by DaySim
hhincome	|-1  – 9999999	|The household annual income, in integer dollars; a negative value is interpreted as missing data in DaySim estimation mode
hhownrent	|1 – 9	|Household own versus rent status; this could be made optional as input, as it is not currently used in the DaySim model code 
hrestype	|1 – 9	|Household residence building type; this could be made optional as input, as it is not currently used in the DaySim model code
hhparcel	|1 – 9999999	|The ID of the parcel on which the household lives; must be a parcel ID found in the raw parcel file
hhhtaz	|1 – 9999999	|The ID of the zone in which the household lives; this could be made optional as input, as the parcel file has the parcel-zone correspondence
hhexpfac	|Real >= 0	|The expansion factor for the household; a non-negative real number that is typically 1.0 in a synthetic population
samptype	|0 - 99	|The type of sample used; this could be made optional as input, as it is not used in the DaySim model code, but can be useful with survey data in model estimation to identify different sample types

Relevant DaySim configuration parameters:
* RawHouseholdPath  (string file name and path)
* RawHouseholdDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)

**Person**

Field	        |Valid Values	|Description
------        | --------------| ---------
hhno	|1 - 9999999	|The household ID number; values must be unique positive integers, and should be in ascending order; must be present in the Household file
pno	|1 – 99	|The person sequence number within the household; values must be unique positive integers within a household, and in ascending order from 1 up to “hhsize” in the Household file 
pptyp	|1 - 8	|Person type (1=full time worker, 2=part time worker, 3=non-worker age 65+, 4=other non-working adult, 5=university student, 6=grade school student/child age 16+, 7=child age 5-15, 8=child age 0-4); this could be made optional and computed within DaySim for synthetic populations based on ACS PUMS; for other survey data, the coding and rules may be more variable and better done outside DaySim
pagey	|0 – 99	|Age in years (integer)
pgend	|1 – 9	|Gender (1=male, 2=female, 9=missing data for estimation)
pwtyp	|0 - 2	|Worker type (0=non-worker, 1=full time worker, 2=part time worker)
pwpcl	|-1 - 9999999	|Usual work location parcel ID; -1 for none/missing, otherwise must be a valid parcel ID present in the Parcel file 
pwtaz	|-1 - 9999999	|Usual work location zone ID; this could be made optional as input as the Parcel file has the parcel-zone correspondence 
pwautime	|-1 - 9999999	|The one-way peak auto travel time between the residence and usual work parcels; a real number of minutes, -1 if no usual work location; could be made optional as input, used as output for calibration
pwautime	|-1 - 9999999	|The one-way peak auto travel distance between the residence and usual work parcels; a real number of miles, -1 if no usual work location; could be made optional as input, used as output for calibration
pstyp	|0 - 2	|Worker type (0=non-student, 1=full time student, 2=part time student if known – part-time distinction not used in DaySim code)
pspcl	|-1 - 9999999	|Usual school location parcel ID; -1 for none/missing, otherwise must be a valid parcel ID present in the Parcel file 
pstaz	|-1 - 9999999	|Usual school location zone ID; this could be optional as input, as the Parcel file has the parcel-zone correspondence  
psautime	|-1 - 9999999	|The one-way peak auto travel time between the residence and usual school parcels; a real number of minutes, -1 if no usual school location; could be made optional as input, used as output for calibration
psautime	|-1 - 9999999	|The one-way peak auto travel distance between the residence and usual school parcels; a real number of miles, -1 if no usual school location; could be made optional as input, used as output for calibration
puwmode	|-1 – 9	|The usual mode used to work; this is optional as it is a placeholder for possible models that may be added to DaySim in the future
puwarrp	|-1 – 9	|The usual arrival period at work; this is optional as it is a placeholder for possible models that may be added to DaySim in the future
puwdepp	|-1 – 9	|The usual departure period from work; this is optional as it is a placeholder for possible models that may be added to DaySim in the future
ptpass	|0 – 1	|Transit pass ownership (0=no, 1=yes); this is computed by DaySim and could be made an optional input in application mode
ppaidprk	|0 – 1	|Worker has to pay to park at work (0=no, 1=yes); this is computedby DaySim and could be made an optional input in application mode
pdiary	|0 – 1	|Survey respondent used their diary? (0=no, 1=yes); this is only relevant for survey data in estimation and could be made optional in application mode
pproxy	|0 – 1	|Survey responses by proxy? (1=no, 2=yes, 3=by mail, 9=missing); this is only relevant for survey data in estimation and could be made optional in application mode
psexpfac	|Real >= 0	|The expansion factor for the person; a non-negative real number; in application mode, this could be made optional since it is set equal to hhexpfac

Relevant DaySim configuration parameters:
* RawPersonPath  (string file name and path)
* RawPersonDelimiter  (ASCII code, 9=tab, 32=space, 44=comma)

_Location: `base_inputs`\\landuse_


## parking_gz.csv

Column | Description
-------|------------
ENS | EMME ensemble 
TAZ | PSRC Soundcast TAZ

_Location: `base_inputs`\\landuse_

## [tod]_roadway_tolls.in
This file does not have a header. Column means its sequence in the file.

Column |EMME Attribute| Description | Value
-------|--------------|-------------|-------
1 | i-node | I node | > 0
2 | j-node | J node | > 0
3 | @toll1 | toll for SOV | >= 0
4 | @toll2 | toll for HOV2 | >= 0
5 | @toll3 | toll for HOV3+ | >= 0
6 | @trkc1 | toll for light truck | >= 0
7 | @trkc2 | toll for medium truck | >= 0
8 | @trkc3 | toll for heavy truck | >= 0

_tod: am, md, pm, ni_  
_Location: `base_inputs`\\tolls\\_

## sc_headways.csv

Column | Description | Value
-------|-------------|--------
LineID | transit line ID | > 0
hdw_6to9 | headway for AM | > 0, <= 999
hdw_9to1530 | headway for MD | > 0, <= 999
hdw_1530to1830 | headway for PM | > 0, <= 999
hdw_1830to6 | headway for NI | > 0, <= 999
id | transit line ID | > 0

_Notes: id is identical to LineID._  
_Location: `base_inputs`\\networks_ 

## transit_stops_2014.csv

Column | Description | Value
-------|-------------|--------
light_rail | flag for light rail stop (1 = yes, 0 = no) | 1/0
commuter_rail | flag for commuter rail stop (1 = yes, 0 = no) | 1/0
brt | flag for BRT stop (1 = yes, 0 = no) | 1/0
ferry | flag for ferry stop (1 = yes, 0 = no) | 1/0
bus | flag for bus stop (1 = yes, 0 = no) | 1/0
express | flag for express bus stop (1 = yes, 0 = no) | 1/0
x | X coordinate | 
y | Y coordinate | 

_Location: `base_inputs`\\landuse_