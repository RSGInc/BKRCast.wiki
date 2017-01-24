This section contains three sub-sections:
- [System Setup](https://github.com/RSGInc/BKRCast/wiki/BKRCast%20Setup#system-setup)
- [Model Setup](https://github.com/RSGInc/BKRCast/wiki/BKRCast%20Setup#model-setup)
- [Model Directory](https://github.com/RSGInc/BKRCast/wiki/BKRCast%20Setup#model-directory)
- [Run Settings](https://github.com/RSGInc/BKRCast/wiki/BKRCast%20Setup#model-run-settings)

## System Setup

To prepare a machine for a BKRCast run, follow the following steps:

### Anaconda Python
* Find your python install folder in windows file explorer and delete the folder ‘ply’ under `Ananconda2\Lib\site-packages`.

### EMME
* Open EMME Desktop
* Go to Tools --> Application Options --> Modeller.

![Setup EMME](images/setup_emme.png)

* Change ‘Python path’ to point to your Anaconda install folder and click “OK”.
* Close EMME

### GitHub
* Start Git LFS by entering `git lfs install` on a command line window.

![Start Git LFS](images/start_git_lfs.png)

## Model Setup
Follow the steps below to setup BKRCast on your machine:

1. Download setup

  * Clone the [BKRCast repository] (https://github.com/rsginc/bkrcast). This is a public repository and primarily contains scripts/programs and configuration files.
  * Clone the [BKRCast inputs repository] (https://github.com/RSGInc/BKRCastInputs). Due to large file sizes this repository will take some time to download all the files to your machine. This is a private repository and as name suggests contains input files.

1. Copy files under `inputs\supplemental\trips` to `outputs\supplemental`
1. Update [input_configuration.py](https://github.com/RSGInc/BKRCast/blob/master/input_configuration.py) and [input_configuration_simple.py](https://github.com/RSGInc/BKRCast/blob/master/input_configuration_simple.py):

  * Set ‘main_inputs_folder’ to the inputs folder on your machine
  * Set ‘daysim_code’ to the daysim folder on your machine

  ![Update input_configuration.py](images/update_input_config.png)

  ![Update input_configuration_simple.py](images/update_input_config_simple.png)

## Model Directory
The working model directory contains following directories/files:

|Name|Type|Description |
|----|----|------------|
|inputs|Directory|Model inputs|
|daysim_2016|Directory|Daysim executable and supporting files|
|scripts|Directory|Python scripts|
|outputs|Directory|Model outputs|
|run_bkrcast.py|File|Main model run file|
|emme_configuration.py|File|Emme configuration settings file|
|input_configuration.py|File|Model configuration settings file|
|input_configuration_simple.py|File|Model configuration settings file - simple version|
|daysim_configuration_template.properties|File|daysim configuration settings template file|
|psrc_to_bkrcast_scripts|Directory| Python scripts used to convert psrc inputs to bkrcast|

## Model Run Settings
Several model run settings are available in [input_configuration.py](https://github.com/RSGInc/BKRCast/blob/master/input_configuration.py) and can be changed as desired.

For example:
* **DaySim household sampling rate:** the rate can be updated using ‘pop_sample’. Where a sampling rate is represented as 1 in X (10 means 1/10 = 0.10). Sampling rates are provided for three feedback iterations.
* **Synthetic population sampling by district:** the sampling method can be changed using ‘sampling option’. Five sampling options are available to choose from and are provided in ‘pop_sample_district’ (each option is a column).
* **Number of assignment iterations:** the assignment iterations are provided through ‘max_iteration_list’. The setting contains values for each of the three feedback iterations.

![Settings in input_configuration.py](images/settings_input_config.png)

A full list of the settings is available [here](Input Configuration Settings).

### emme_configuration.py

|Setting|Value|Description|
|-------|-----|-----------|
|project|'Projects/LoadTripTables/LoadTripTables.emp'|Project name in Emme database|
|network_summary_project|'Projects/LoadTripTables/LoadTripTables.emp'|Project name in Emme database to be used in network summary|
|tod_networks|['am', 'md', 'pm', 'ni']|Time period names|
|sound_cast_net_dict|{'5to9' : 'am', '9to15' : 'md', '15to18' : 'pm', '18to5' : 'ni'}|Time period dictionary|
|load_transit_tod|['5to9', '9to15', '15to18', '18to5']|Transit time periods|
|mode_file|'modes.txt'|Network mode filename|
|transit_vehicle_file|'vehicles.txt' |Transit vehicle filename to append to time period|
|base_net_name| '_roadway.in'|Roadway network file name to append to time period|
|turns_name|'_turns.in'|Turns file name to append to time period|
|transit_name|'_transit.in'| Transit network file name to append to time period|
|shape_name|'_link_shape_1002.txt'|
|no_toll_modes|['s', 'h', 'i', 'j']|No toll modes|
|unit_of_length|'mi'|Units of length in Emme|
|coord_unit_length|0.0001894|Network links measured in feet, converted to miles (1/5280)|
|headway_file|'sc_headways.csv'|Transit headway file|
|log_file_name|'skims_log.txt'|Log filename for skimming process|
|STOP_THRESHOLD| 0.025|
|parallel_instances|4|Number of simultaneous parallel processes. Must be a factor of 4.|
|max_iter|50 |Assignment convergence criteria|
|best_relative_gap|0.01 |Assignment convergence criteria|
|relative_gap|.0001|Relative gap|
|normalized_gap|0.01|Normalized gap|
|MIN_EXTERNAL| 1511 |Minimum external zone id|
|MAX_EXTERNAL|1528|Minimum external zone id| 
|HIGH_TAZ|1359|Maximum internal zone id|
|LOW_PNR|1360 |Minimum park and ride zone id|
|HIGH_PNR|1510|Maximum park and ride zone id|
|SPECIAL_GENERATORS|{"SeaTac":1356,"Tacoma Dome":1357,"exhibition center":1359, "Seattle Center":1358}|Special generators, key=name, value=zone id|
|feedback_list|['Banks/5to9/emmebank','Banks/15to18/emmebank']|
|hwy_tod|{'am':4,'md':6,'pm':3,'ni':11}|Duration for highway time periods, in hours|
|tods|['5to9', '9to15', '15to18', '18to5']|Time period labels in Emme|
|project_list|['Projects/' + tod + '/' + tod + '.emp' for tod in tods]|List of projects in Emme|
|hdf5_maingroups|["Daysim","Emme","Truck Model","UrbanSim"]|Main group names in HDF5 files|
|hdf5_emme_subgroups|tods|Sub-groups in the Emme group|
|emme_matrix_subgroups|["Highway", "Walk", "Bike", "Transit"]|Sub-groups in Emme matrix|
|hdf5_urbansim_subgroups|["Households","Parcels","Persons"]|Sub-groups in the urbansim group|
|hdf5_freight_subgroups|["Inputs","Outputs","Rates"]|Sub-groups in the freight(truck) group|
|hdf5_daysim_subgroups|["Household","Person","Trip","Tour"]|Sub-groups in the DaySim group|
|skim_matrix_designation_all_tods| ['t','c'] |Time (t) and direct cost (c) skims|
|skim_matrix_designation_limited|['d']|Distance skim|
|distance_skim_tod|['5to9', '15to18']|Time periods to skim distance|
|generalized_cost_tod|['5to9', '15to18']|Time periods to skim cost|
|gc_skims|{'light_trucks' : 'lttrk', 'medium_trucks' : 'metrk', 'heavy_trucks' : 'hvtrk', 'sov' : 'svtl2'}|Sub-modes within modes to skim generalized cost, key=mode, value=sub-mode|
|bike_walk_skim_tod|['5to9']|Time period for bike and walk skims|
|transit_skim_tod|load_transit_tod|Time period for transit skims|
|transit_submodes|['b', 'c', 'f', 'p', 'r']|Transit sub-modes
|transit_node_attributes|{'headway_fraction' : {'name' : '@hdwfr', 'init_value': .5},'wait_time_perception' :  {'name' : '@wait', 'init_value': 2},'in_vehicle_time' :  {'name' : '@invt', 'init_value': 1}}|Transit stop attributes, key = attribute, value = dictionary of sub-attributes|
|transit_node_constants|{'am':{'4943':{'@hdwfr': '.1', '@wait' : '1', '@invt' : '.70'},'4944':{'@hdwfr': '.1', '@wait' : '1', '@invt' : '.70'},'4945':{'@hdwfr': '.1', '@wait' : '1', '@invt' : '.70'},'4952':{'@hdwfr': '.1', '@wait' : '1', '@invt' : '.70'},'4961':{'@hdwfr': '.1', '@wait' : '1', '@invt' : '.70'}},'pm':{'4943':{'@hdwfr': '.1', '@wait' : '1', '@invt' : '.70'},'4944':{'@hdwfr': '.1', '@wait' : '1', '@invt' : '.70'},'4945':{'@hdwfr': '.1', '@wait' : '1', '@invt' : '.70'},'4952':{'@hdwfr': '.1', '@wait' : '1', '@invt' : '.70'},'4961':{'@hdwfr': '.1', '@wait' : '1', '@invt' : '.70'}}}|Transit stop constants, key = time period, value = dictionary of sub-constants| 
|transit_network_tod_dict|sound_cast_net_dict|Transit network time periods and corresponding Emme labels|
|transit_tod|{'5to9' : {'4k_tp' : 'am', 'num_of_hours' : 4},'9to15' : {'4k_tp' : 'md', 'num_of_hours' : 6},'15to18' : {'4k_tp' : 'pm', 'num_of_hours' : 3},'18to5' : {'4k_tp' : 'ni', 'num_of_hours' : 2}}|Transit time period labels and duration in hours|
|zone_file|'inputs/Fares/transit_fare_zones.grt'| transit fare by zone|
|peak_fare_box|'inputs/Fares/am_fares_farebox.in'|
|peak_monthly_pass|'inputs/Fares/am_fares_monthly_pass.in'|
|offpeak_fare_box|'inputs/Fares/md_fares_farebox.in'|
|offpeak_monthly_pass|'inputs/Fares/md_fares_monthly_pass.in'|
|fare_matrices_tod|['5to9', '9to15']|Time periods for transit fare matrices|
|intrazonal_dict| {'distance' : 'izdist', 'time auto' : 'izatim', 'time bike' : 'izbtim', 'time walk' : 'izwtim'}|
|taz_area_file|'inputs/intrazonals/taz_acres.in'|Zone area file|
|origin_tt_file|'inputs/intrazonals/origin_tt.in'|Origin travel time file|
|destination_tt_file|'inputs/intrazonals/destination_tt.in'|Destination travel time file|
|supplemental_loc|'outputs/supplemental/'|Location of supplemental trip files| 
|hdf_auto_filename|'inputs/4k/auto.h5'|Auto file name|
|hdf_transit_filename|'inputs/4k/transit.h5'|Transit file name (not used?)|
|group_quarters_trips|'outputs/supplemental/group_quarters/'|Group quarter trips label in Emme databank|
|ext_spg_trips|'outputs/supplemental/ext_spg/'|External and special generator trips label in Emme databank|
|supplemental_modes|['svtl2', 'trnst', 'bike', 'h2tl2', 'h3tl2', 'walk', 'lttrk','metrk','hvtrk']|Supplemental trip modes|
|hh_trip_loc|'/supplemental/generation/rates/hh_triprates.in'|Household trip rates file|
|nonhh_trip_loc|'/supplemental/generation/rates/nonhh_triprates.in'|Non-household trip rates file|
|puma_taz_loc|'/supplemental/generation/ensembles/puma00.ens'|
|taz_data_loc|'/supplemental/generation/landuse/tazdata.in'|Zonal data file|
|pums_data_loc|'/supplemental/generation/pums/' |Location of the PUMS data|
|externals_loc|'/supplemental/generation/externals.csv'|External trips file|
|spg_general|{1357: 1682,1359: 7567,1358: 14013}|Special generators - general, key = zone id, value = number of trips|
|spg_airport|{1356: 101838}|Special generators - airport, key = zone id, value = number of trips|
|am_skim_file_loc|'inputs/5to9.h5'|Location of the AM skim file|
|pm_skim_file_loc|'inputs/15to18.h5'|Location of the PM skim file|
|trip_table_loc|'outputs/prod_att.csv'|Production and attraction trip table file|
|output_dir|'outputs/supplemental/'|Output directory for supplemental trips|
|ext_spg_dir|'outputs/supplemental/ext_spg'|Output directory for external and special generator trips (where is it used?)|
|gq_directory|'outputs/supplemental/group_quarters'|Output directory for group quarter trips (where is it used?)|
|gq_trips_loc|'outputs/gq_prod_att.csv'|Group quarter trips file|
|supplemental_project|'projects/supplementals/supplementals.emp'|Supplemental trips project name|
|bal_iters|5|
|autoop|16.75|Auto operation costs (in hundreds of cents per mile?)|
|avotda|0.0303|Value of time (VOT) for drive-alone|
|toll_modes_dict|{'asehdimjvutbpfl' : 'aedmvutbpfl', 'asehdimjvutbpwl' :'aedmvutbpwl', 'ahdimjbp' : 'admbp'}|