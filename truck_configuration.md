|Settings|Value|Description|
|-------|---------|--------|
|truck_model_project|'Projects/TruckModel/TruckModel.emp'|Emme project name for truck model|
|districts_file|'districts19_ga.ens'|District file name|
|truck_trips_h5_filename|'inputs/4k/auto.h5'|Truck trips file name|
|truck_base_net_name|'am_roadway.in'|Base network file name for truck model|
|truck_generalized_cost_tod|{'5to9' : 'am', '15to18' : 'pm'}|Time periods for truck generalized cost|
|tod_list|['am','md', 'pm', 'ni']|Time periods for truck model|
|LOW_STATION|1511|Minimum external zone id|
|HIGH_STATION|1528|Maximum external zone id|
|EXTERNAL_DISTRICT|'ga08'|External district label|
|truck_adjustment_factor|{'ltpro': 0.544,'mtpro': 0.545,'htpro': 0.530,'ltatt': 0.749,'mtatt': 0.75,'htatt': 1.0}|Truck adjustment factors by truck class (light, medium, and heavy) and production/attraction. key=truck class by prod/att, value = adjustment factor|