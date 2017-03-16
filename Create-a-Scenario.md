This section provides guidance on steps necessary to perform in order to reflect the changes in existing model conditions such as transportation infrastructure, land use, or household/person socio-economics. Following are a few such scenarios:

* [Network Changes](https://github.com/RSGInc/BKRCast/wiki/Create-a-Scenario#network-changes)
* [Employment Change](https://github.com/RSGInc/BKRCast/wiki/Create-a-Scenario#employment-change)
* [Population Change](https://github.com/RSGInc/BKRCast/wiki/Create-a-Scenario#population-change)
* [Update Model Coefficients](https://github.com/RSGInc/BKRCast/wiki/Create-a-Scenario#update-model-coefficients)
* [Adding/Splitting a Zone](https://github.com/RSGInc/BKRCast/wiki/Create-a-Scenario#addingsplitting-a-zone)

## Network Changes
In the instances where there are new highway or transit network developments, the changes can be reflected by editing the networks in Emme environment and exporting the networks in formats required in the model system. 

Highway network could see addition/deletion of roads, or change in road attributes such as number of lanes, speed, HOV lanes etc. Transit network could see addition/deletion of a transit service or transit stops, modification to a route, fare updates, headway updates etc. Depending on the nature of network change, one or multiple of the following network related files are required to be updated:

|Name|Type|
|:----|:-----|
|`inputs/networks/`[tod]_roadway.in|Roadway network file by time of day (tod): am, md, pm, ni
|`inputs/networks/`[tod]_linkshape.in|Roadway network shape by time of day (tod): am, md, pm, ni
|`inputs/networks/`[tod]_transit.in|Transit network file by time of day (tod): am, md, pm, ni
|`inputs/networks/`[tod]_turns.in|Turns network file by time of day (tod): am, md, pm, ni
|`inputs/networks/`vehicles.txt|List of transit vehicles and characteristics
|`inputs/networks/`modes.txt|List of modes and their characteristics
|`inputs/networks/`sc_headways.csv|Transit headways by route and time period
|`inputs/networks/rdly/`[tod]_rdly.txt|Road delays by time of day (tod): am, md, pm, ni
|`inputs/networks/fixes/`[tod]_roadway.in|Roadway network changes for ferries by time of day (tod): am, md, pm, ni. These files provide changes on top of what is already in the network.
|`inputs/accessibility/`transit_stops_2014.csv|A list of transit stops with sub-mode flags. The file is structured as: light_rail, commuter_rail, brt, ferry, bus, express, x_coord (feet), y_coord (feet)

If network changes resulted in changes to park-and-ride locations then the daysim input file `inputs/p_r_nodes.csv` should be updated. The details of the fields in the file are provided [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#park-and-ride-nodes-p_r_nodescsv) 

## Employment Change
In future, some areas may see growth/decline in employment due to increase/decrease in business establishments or some other reasons. In addition, the distribution of different employment types could change over the years. 
In order to reflect those changes in the model, following DaySim input file needs to be updated: 

* Primary parcel file (`parcels_file_folder/`parcels_urbansim.txt)

If PSRC provides the parcel file, make sure to check the `taz_p` field. If it is based on the SoundCast TAZ system, it has to be converted to the BKRCast TAZ system. A utility script `psrc2bkr_parcel.py` can be used to for this conversion.

After updating the primary parcel file and before starting a model run, make sure to have `run_accessibility_calcs=True` in the input configuration file ([input_configuration.py](https://github.com/RSGInc/BKRCast/blob/master/input_configuration.py)).

## Population Change
Population is likely to increase in future, however, it may not increase proportionately geographically. A change in employment may also alter the existing geographic distribution of the population. To accommodate a change in population following two input files need to be updated:

1. Primary parcel file (`parcels_file_folder/`parcels_urbansim.txt)
1. Synthetic population (`inputs/`hh_and_persons.h5)

After updating the primary parcel file and before starting a model run, make sure to have `run_accessibility_calcs=True` in the input configuration file ([input_configuration.py](https://github.com/RSGInc/BKRCast/blob/master/input_configuration.py)).

## Update Model Coefficients
The model system may need to be calibrated and validated with the availability of new data sets to further improve representation of current travel patterns in the region. A calibration of the resident travel pattern will result in updated DaySim coefficient files. The updated coefficients file should be replaced in the [coefficients folder](https://github.com/RSGInc/BKRCastInputs/tree/master/inputs/coefficients) under the inputs directory.

Descriptions of the coefficient files are provided [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#coefficients).

## Adding/Splitting a Zone
A future scenario may require modifying existing zones in the model system. The modifications may include splitting an existing zone into multiple or merging multiple zones into one. These changes would result in new zone labels and zonal attributes for the affected zones. The affected zones should be updated or added in the model system. To do so, the following model inputs needs to be revisited and updated:   

* **Primary parcel file** (`urbansim_parcels.txt`) - Update zone correspondence (`taz_p`) of the parcels residing in the affected zones. Here it is assumed that a zone is split along the parcel edges which means that no parcel would correspond to more than one zone. Details of the parcel file are [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#primary-parcel-file-parcels_urbansimtxt).

* **Zone index file** (`TAZIndex.txt`) - Update zone ids and corresponding fields in the zone index file. This file is an input to DaySim and indicates which zone numbers are valid. Details of the zone index file are [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#zone-file-tazindextxt).

* **Synthetic population** (`hh_and_persons.h5`) - For the households and persons in the affected zones, update household zone (`hhtaz`) in HOUSEHOLD and usual work location (`pwtaz`) and usual school location (`pstaz`) in PERSON. The synthetic population file is an input to DaySim and provides population (households and persons) characteristics of the model region. Details of the synthetic population file are [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5).

* **Zone to district correspondence** (`TAZ_District_CrossWalk.csv`) - For the affected zones, update/add the zone ids and corresponding districts in the correspondence file. This file is used in popsampler process to identify zones corresponding to a district. Details of the zone index file are [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#zone-to-district-correspondence-taz_district_crosswalkcsv).

* **Intra-zonal files** - The following intra-zonal related files needs to be updated to reflect the affected zones.
  * _Origin terminal times_ (`origin.tt`) - Update/add terminal times at the affected origin zones.
  * _Destination terminal times_ (`destination.tt`) - Update/add terminal times at the affected destination zones.
  * _Zone area_ (`taz_acres.in`) - Update/add zone and corresponding area for the affected zones.

  Details of the above intra-zonal files are [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#intrazonals).

* **Truck files** - Several truck files needs to be updated to reflect the affected zones in the truck model. 
  * _Zone partitions_ (`district19_ga.ens`) - Update/add zone partition for the affected zones
  * _Zonal data_ (`tazdata.in`) - Update land use variables (households by income, employment, group quarter population, college (full-time) enrollment) for the affected zones.
  * _Household empoyment data_ (`hhemp.in`) - Update/add household and employment data for the affected zones
  * _Truck shares_ (`agshar.in`, `equipshar.in`, `minshar.in`, `prodshar.in`, `tcushar.in`, `whlshar.in`) - Update/add employment shares by industry type for the affected zones.
  * _External trips_ (`medium_trucks_ee.in`, `medium_trucks_ie.in`, `medium_trucks_ei.in`, `heavy_trucks_ee.in`, `heavy_trucks_ie.in`, `heavy_trucks_ei.in`) - if applicable, update/add internal-external trips by truck type (medium or heavy) for the affected zones.

   Details of the above truck files are [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#trucks).
 