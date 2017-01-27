The table below lists the directories and files in the inputs folder.

|Name|Type|Description|
|:----|:----|:-----------|
|**Network**|
|networks|Directory|network inputs|
|vdfs|Directory|volume-delay functions|
|Fares|Directory|transit fare files|
|tolls|Directory|toll inputs|
|**Supplemental Models**|
|bikes|Directory|bike model inputs|
|trucks|Directory|truck model inputs|
|supplemental|Directory|supplemental model inputs|
|4k|Directory|
|etc|Directory|
|**Skim And Assignment**|
|IntraZonals|Directory|input files for intra-zonal travel time calculations|
|skim_params|Directory|parameter settings for skimming and assignment|
|daysim_outputs_seed_trips.h5|File|DaySim seed trips for initial assignment|
|skim_flags.csv|File|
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