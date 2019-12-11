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

_Location: inputs\\tolls\\_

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
_Location: inputs\\tolls\\_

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
_Location: inputs\\networks_ 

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