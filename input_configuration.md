# Overview
This file contains model run settings such as data directory, what components to run, and number of iterations, among others.  It is recommended to start with the [primary settings](#primarysettings). The following is a summary of settings available in the file:

* [Primary Settings](#primarysettings)
  * Settings that must be updated for a new setup
* [Subprocess flags](#subprocessflags)
  * Switches to turn model subcomponents on or off
* [Feedback Loops Settings](#feedbackloopsettings)
  * Settings related to feedback iterations 
* [Accessibility Calculations](#accessibilitycalculations)
  * Settings for the accessibility calculations subprocess
* [Input Checks](#inputchecks)
  * Settings for input checks
* [DaySim](#daysim)
  * Settings related to a DaySim run
* [Bike Model Settings](#bikemodelsettings)
  * Settings for the bike model
* [Truck Model Settings](#truckmodelsettings)
  * Settings for the truck model
* [Calibration/Validation Settings](#calibrationvalidationsettings)
  * Settings for generating calibration and validation summaries
* [Benefit-Cost Tool Settings](#benefitcosttoolsettings)
  * Settings for the benefit-cost tool
* [Map Configuration Settings](#mapconfigurationsettings)
  * Settings for map comparisons

The following is a complete list of settings and their descriptions:

# File Content
|Setting|Value|Description|
|-------|-----|-----------|
|**<a name="primarysettings">Primary Settings</a>**|||
|project_folder|'E:/Projects/Clients/ bkr/ model/ bkrcast_tod_new'|BKRCast model directory; this needs to be updated for a new setup
|parcels_file_folder|'E:/Projects/Clients/ bkr/ model/ bkrcast_tod_new/ inputs/ 2014/landuse'| Primary parcel file location; this needs to be updated for a new setup
|base_year|'2014'|Base year
|scenario_name|'2014'|Scenario name; this is the name of the folder with scenario inputs under the inputs folder 
|daysim_code|'[working_folder]/ daysim_2016'|Path of the folder with DaySim executable 
|main_inputs_folder|'[working_folder]/ inputs'|Path of the inputs folder 
|base_inputs|main_inputs_folder + scenario_name|Path of the scenario inputs
|master_project|'LoadTripTables'|Master project name
|**<a name="subprocessflags">Subprocess Flags</a>**|
|run_update_parking|False|Flag to update parking; set to `True` if new parking data or a future-year scenario|
|run_convert_hhinc_2000_2010|False|Flag to convert household income from 2000 dollars to 2010 dollars; set to `True` if running year 2010 scenario and using year 2000 household data|
|run_accessibility_calcs|True| Flag to run accessibility (parcel buffering) calculations; set to `True` if an updated primary parcel file with new land-use data|
|run_copy_daysim_code|True|Flag to copy DaySim code to the DaySim directory used in the model; set to `True` if a new setup  is created or DaySim code is updated in the DaySim folder
|run_setup_emme_project_folders|True|Flag to set up Emme project folders; set to `True` for a new setup
|run_setup_emme_bank_folders|True|Flag to set up Emme bank folder; set to `True` for a new setup
|run_copy_large_inputs|False|Flag to copy large inputs to appropriate directories; keep it to `False` as inputs are already in appropriate places (this switch will be eliminated soon)
|run_copy_seed_supplemental_trips|True|Flag to copy seed supplemental trips; set to `True` unless trips under `outputs/supplemental` are already available|
|run_import_networks|True|Flag to import network; this switch can be set to `False` while debugging and once a previous run has already imported the network to the Emme database; it is recommended to set this to `True` while doing a full model run
|run_copy_seed_skims|True|Flag to copy seed skims that DaySim will use on the first iteration; if this switch is set to `True`, confirm availability of skims under `base_inputs +'/seed_skims'`; set to `False` to have model start building skims using DaySim seed trips or if skims have already been started under the `inputs` folder
|create_no_toll_network|True|Flag to create no toll network|
|run_skims_and_paths_seed_trips|True|Flag to build starting skims (skimming and assignment) using DaySim seed trips; this flag is an alternative to `run_copy_seed_skims`; if both flags are set to `False`, make sure that starting skims are available under the `inputs` folder
|should_build_shadow_price|True|Flag to build shadow prices; if set to `True`, work and school shadow prices are updated using converged skims after the feedback iterations and then DaySim and assignment are run; set to `False` if work and school location shadow prices are not a concern 
|run_skims_and_paths|True|Flag to run skimming and assignment; it is recommended to keep this switch as `True` as it is useful while debugging; setting the switch to `False` skips it
|run_truck_model|True|Flag to run truck model; it is recommended to keep this switch as `True` as it is useful while debugging; setting the switch to `False` skips it
|run_supplemental_trips|True|Flag to run supplemental trips model; it is recommended to keep this switch as `True` as it is useful while debugging; setting the switch to `False` skips it
|run_daysim|True|Flag to run DaySim; it is recommended to keep this switch as `True` as it is useful while debugging; setting the switch to `False` skips it
|run_accessibility_summary|True|Flag to run accessibility summaries; set to `False` if buffered file statistics are not needed
|run_network_summary|False|Flag to run network summaries; set to `True` to generate validation reports
|run_bkrcast_summary|True|Flag to run BKRCast demand summaries; set to `False` if demand summaries are not needed
|run_create_daily_bank|False|Flag to create daily network with volumes; this will add counts and daily assignment summary to a new Emme project. It outputs a csv file daily link-level results; this flag is useful for assignment validation
|run_ben_cost|True|Flag to run benefit-cost analysis; set to `False` if benefit-cost analysis is not required
|run_truck_summary|True|Flag to run truck summaries after truck model is run; set to `False` truck summaries are not needed
|run_daysim_report|True|Flag to run DaySim report; this flag is activated only if `run_bkrcast_summary` is set to `True`
|run_day_pattern_report|True|Flag to run day pattern report; this flag is activated only if `run_bkrcast_summary` is set to `True`
|run_mode_choice_report|True|Flag to run mode choice report; this flag is activated only if `run_bkrcast_summary` is set to `True`
|run_dest_choice_report|True|Flag to run destination choice report; this flag is activated only if `run_bkrcast_summary` is set to `True`
|run_long_term_report|True|Flag to run long-term choice report; this flag is activated only if `run_bkrcast_summary` is set to `True`
|run_time_choice_report|True|Flag to run time of day choice report; this flag is activated only if `run_bkrcast_summary` is set to `True`
|run_district_summary_report|True|Flag to run district summary; this flag is activated only if `run_bkrcast_summary` is set to `True`
|run_landuse_summary|True|Flag to run land-use inputs summary; this summarizes parcels and the synthetic population
|run_tableau_db|False|Flag to run Tableau software to display results on web; set to `True` if Tableau software license is available to display results on the web
|**<a name="feedbackloopsettings">Feedback Loop Settings</a>**|||
|pop_sample|[10, 2, 1]|DaySim population sampling rate by feedback loop, used in pop sampler|
|max_iterations_list|[10, 100, 100]|Assignment iterations by feedback loop|
|min_pop_sample_convergence_test|10|
|shadow_work|[2, 1, 1]|
|shadow_con|30|%RMSE for shadow pricing to consider being averaged
|**Log File Settings**|||
|main_log_file|'bkrcast_log.txt'|primary log file
|good_thing|["cookie", "run", "puppy", "seal sighting",  "beer", "snack", "nap", "venti cinnamon dolce latte"]|A list of strings to print out at the end of a successful run
|**<a name="accessibilitycalculations">Accessibility Calculations</a>**|||
|parcels_file_name|'parcels_urbansim.txt'|Primary parcel file with land-use data|
|buffered_parcels|'buffered_parcels.dat'|Buffered parcel file name|
|output_parcels|'inputs/ buffered_parcels.dat'|Output buffered parcel file|
|transit_stops_name|'inputs/accessibility/ transit_stops_2014.csv'|Transit stops file|
|nodes_file_name|'inputs/accessibility/ all_streets_nodes_2014.csv'|All street nodes file|
|links_file_name|'inputs/accessibility/ all_streets_links_2014.csv'|All street links file|
|military_file|'inputs\\accessibility\\ parcels_military.csv'|Parcels with military employment
|jblm_file|'inputs\\accessibility\\\ distribute_jblm_jobs.csv'|
|daily_parking_cost|'inputs\\accessibility\\ daily_parking_costs.csv'|Daily parking cost
|hourly_parking_cost|'inputs\\accessibility\\ hourly_parking_costs.csv'|Hourly parking cost
|input_ensemble|'inputs\\parking_gz.csv'|
|max_dist|24140.2|Maximum buffered distance in meters (15 miles?)|
|distances|{1: 2640,2: 5280}|Buffer distances, key=buffer type (1 or 2), value=distance in feet. The two buffer distances are used in calculating accessibilities to different land-use. The two buffer distances are sort of for walk and bike, but buffer variables are used in a lot of models, including destination choice, and we tested whether a somewhat smaller or large buffer worked better in destination and used that. For transit accessibility, there are fields in the buffered parcel file providing distance to transit stops.|
|parcel_attributes|{"sum": ["HH_P", "STUGRD_P", "STUHGH_P", "STUUNI_P", "EMPMED_P", "EMPOFC_P", "EMPEDU_P", "EMPFOO_P", "EMPGOV_P", "EMPIND_P","EMPSVC_P", "EMPOTH_P", "EMPTOT_P", "EMPRET_P","PARKDY_P", "PARKHR_P", "NPARKS", "aparks", "daily_weighted_spaces", "hourly_weighted_spaces"], "ave": [ "PPRICDYP", "PPRICHRP"],}|Attributes of the input parcel file; key = functions applied when aggregating over buffers, value = fields|
|col_order|[u'parcelid', u'xcoord_p', u'ycoord_p', u'sqft_p', u'taz_p', u'lutype_p', u'hh_p',u'stugrd_p', u'stuhgh_p', u'stuuni_p', u'empedu_p', u'empfoo_p',u'empgov_p', u'empind_p', u'empmed_p', u'empofc_p', u'empret_p',u'empsvc_p', u'empoth_p', u'emptot_p', u'parkdy_p', u'parkhr_p',u'ppricdyp', u'pprichrp', u'hh_1', u'stugrd_1', u'stuhgh_1',u'stuuni_1', u'empedu_1', u'empfoo_1', u'empgov_1', u'empind_1',u'empmed_1', u'empofc_1', u'empret_1', u'empsvc_1', u'empoth_1',u'emptot_1', u'parkdy_1', u'parkhr_1', u'ppricdy1', u'pprichr1',u'nodes1_1', u'nodes3_1', u'nodes4_1', u'tstops_1', u'nparks_1',u'aparks_1', u'hh_2', u'stugrd_2', u'stuhgh_2', u'stuuni_2',u'empedu_2', u'empfoo_2', u'empgov_2', u'empind_2', u'empmed_2',u'empofc_2', u'empret_2', u'empsvc_2', u'empoth_2', u'emptot_2',u'parkdy_2', u'parkhr_2', u'ppricdy2', u'pprichr2', u'nodes1_2',u'nodes3_2', u'nodes4_2', u'tstops_2', u'nparks_2', u'aparks_2',u'dist_lbus', u'dist_ebus', u'dist_crt', u'dist_fry', u'dist_lrt', u'dist_park']|Column names in the output buffered parcel file. The order of the fields matters in all DaySim files.|
|transit_attributes|["tstops"]|Attribute in the transit file|
|intersections|["nodes1", "nodes3", "nodes4"]|Attributes in the intersection file|
|transit_modes|{"lbus": "bus", "ebus": "express","fry": "ferry", "crt": "commuter_rail", "lrt": "light_rail"}|Transit modes; would compute nearest distance to these; key=resulting parcel columns (minus suffix), value=names in the add-on dataset|
|**<a name="inputchecks">Input Checks</a>**|||
|commonly_missing_files|['buffered_parcels.dat', 'tazdata.in']|Files that are usually missing|
|**<a name="daysim">DaySim</a>**|||
|households_persons_file|r'inputs\ hh_and_persons.h5'|Synthetic population file
|sampling_option|2|District sampling option to be picked from five options available in pop_sample_district. This setting is used in population sampler to create a synthetic population. This setting is not used by DaySim. DaySIm settings are in the properties file.
|pop_sample_district|{'BKR':[1,4,2],<br>'Seattle':[1,0.50,0.50],<br>'Rest of King':[1,0.20,0.20],<br>'Pierce':[1,0.10,0.10],<br>'Snohomish':[1,0.10,0.10],<br>'Kitsap':[1,0.10,0.10]}|Three population sampling options; each column represents an option. Sampling plans were derived from Daysim ABM stochastic variation analysis, April 2017. To change  sampling rate for a region in a sampling option, change the corresponding column for the region. For example, for outside, change the same column for every region other thn BKR|
|zone_district_file|TAZ_District_CrossWalk.csv|Zone-to-district correspondence|
|taz_sample_rate_file|taz_sample_rate.txt|Intermediate output|
|**<a name="bikemodelsettings">Bike Model Settings</a>**|||
|bike_assignment_tod|['6to9']|Time period for bike assignment|
|aadt_dict|{'volume_wt': {1: 0.368, 2: 1.40, 3: 7.157}}|Distance perception penalties for link AADT; 1 is 10k-20k, 2 is 20k-30k, 3 is 30k+; no penalty applied for AADT < 10k|
|aadt_bins|[0, 10000, 20000, 30000, 9999999]|AADT segmentation breaks to apply volume penalties
|aadt_labels|[0,1,2,3]|Corresponding "bucket" labels for AADT segmentation for aadt_dict|
|bike_facility_crosswalk|{'@bkfac': {  0:'none', 1:'premium', 2:'standard',3:'standard', 4:'standard'}}| bike facility classification|
|facility_dict|{'facility_wt': {'premium': -0.160,'standard': -0.108, 'none': 0}}|Perception factor values corresponding to these tiers, from Broch et al., 2012|
|slope_dict|{'slope_wt': {1: .371,2: 1.203,3: 3.239}}|Perception factor values for 3-tiered measure of elevation gain per link gain per link; 1=between 2-4% grade, 2=between 4-6% grade, 3=greater than 6% grade|
|slope_bins|[-1, 0.02, 0.04, 0.06, 1]|Bin definition of total elevation gain (per link)|
|slope_labels|[0,1,2,3]|Labels|                
|avg_bike_speed|10|Average bike speed in miles per hour|
|bike_link_vol|'outputs/ bike_volumes.csv'|Output file for bike volumes|
|bike_count_data|'inputs/bikes/ bike_counts.csv'|Output file for bike counts|
|bike_skim_mult|100|Multiplier for storing skim results|
|**<a name="truckmodelsettings">Truck Model Settings</a>**|||
|truck_model_project|'Projects/TruckModel/ TruckModel.emp'|Emme project name for truck model|
|districts_file|'districts19_ga.ens'|District file name|
|truck_trips_h5_filename|'inputs/4k/ auto.h5'|Truck trips file name|
|truck_base_net_name|'am_roadway.in'|Base network file name for truck model|
|truck_generalized_cost_tod|{'5to9':'am', '15to18':'pm'}|Time periods for truck generalized cost|
|LOW_STATION|1511|Minimum external zone ID|
|HIGH_STATION|1528|Maximum external zone ID|
|EXTERNAL_DISTRICT|'ga08'|External district label|
|truck_adjustment_factor|{'ltpro':0.544, 'mtpro':0.545, 'htpro':0.530, 'ltatt':0.749, 'mtatt':0.75, 'htatt':1.0}|Truck adjustment factors by truck class (light, medium, and heavy) and production/attraction; key=truck class by prod/att, value = adjustment factor|
|**<a name="calibrationvalidationsettings">Calibration/Validation Settings</a>**|||
|h5_results_file|'outputs/ daysim_outputs.h5'|Filename for DaySim output in HDF5 format|
|h5_results_name|'DaysimOutputs'|Name of the output|
|h5_comparison_file|'scripts/summarize/ inputs/ calibration/ survey.h5'|Data in HDF5 format to compare with the model|
|h5_comparison_name|'Survey'|Name of the data|
|guidefile|'scripts/summarize/ inputs/ calibration/ CatVarDict.xlsx'|
|districtfile|'scripts/summarize/ inputs/ calibration/ TAZ_TAD_County.csv'|Zone-to-district and county correspondence
|FAZ_TAZ|'scripts/summarize/inputs/ calibration/ FAZ_TAZ.xlsx'|FAZ-to-TAZ correspondence
|LEHD_work_flows|'scripts/summarize/ inputs/ calibration/ HFAZ_WFAZ_LEHD2014.xlsx'|Longitudinal Employer Household Dynamics (LEHD) worker flows
|acs_data|'scripts/summarize/ inputs/ calibration/ ACS_2014.xlsx'|ACS 2014 data file
|report_output_location|'outputs'|Location to output reports|
|network_summary_files|['5to9_transit', '9to15_transit', 'counts_output', 'network_summary']|Network summary files
|fac_type_dict|{'highway' : 'ul3 = 1 or ul3 = 2', 'arterial' : 'ul3 = 3 or ul3 = 4 or ul3 = 6', 'connectors' : 'ul3 = 5'}|
|extra_attributes_dict|{'@tveh' : 'total vehicles', '@mveh' : 'medium trucks', '@hveh' : 'heavy trucks', '@vmt' : 'vmt', '@vht' : 'vht', '@trnv' : 'buses in auto equivalents', '@ovol' : 'observed volume', '@bveh' : 'number of buses'}|
|transit_extra_attributes_dict|{'@board' : 'total boardings', '@timtr' : 'transit line time'}|
|counts_file|'TrafficCounts_Mid.txt'|Highway counts
|truck_counts_file|r'scripts/summarize/ inputs/ network_summary/ truck_counts_2014.csv'|Truck counts
|observed_boardings_file|'scripts/summarize/ inputs/ network_summary/ transit_boardings_2014.csv'|Observed transit boardings
|aadt_counts_file|'soundcast_aadt.csv'|AADT counts
|tptt_counts_file|'soundcast_tptt.csv'|TPTT counts
|out_lu_summary|r'outputs/ landuse_summary.xlsx'|
|net_summary_file|'network_summary.csv'|
|counts_output_file|'counts_output.csv'|
|screenlines_file|'screenline_volumes.csv'|
|daily_network_fname|'outputs/ daily_network_results.csv'|
|uc_list|['@svtl1', '@svtl2', '@svtl3', '@h2tl1', '@h2tl2', '@h2tl3','@h3tl1', '@h3tl2', '@h3tl3', '@lttrk', '@mveh', '@hveh', '@bveh']|User classes
|output_list|['prod_att.csv', 'gq_prod_att.csv', 'network_summary.csv', 'counts_output.csv', 'daysim_outputs.h5', 'screenline_volumes']|
|**<a name="benefitcosttoolsettings">Benefit Cost Tool Settings</a>**|||
|bc_outputs_file|'outputs/ BenefitCost.xlsx'|Output of the benefit-cost analysis|
|output_name|'TransFu2010'|Output
|pollutant_file|'scripts/summarize/ inputs/ benefit_cost/ pollutant_rates.csv'|
|injury_file|'scripts/summarize/ inputs/ benefit_cost/ injury_rates.csv'|
|HOUSEHOLD_VOT|25|Household value of time (cents per min?)
|TRUCK_VOT|50|Truck value of time (cents per min?)
|MINS_HR|60|Number of minutes in an hour
|CENTS_DOLLAR|100|Cents per dollar
|LOW_INC_MAX|25000|Maximum limit of low-income category
|MAX_INC|10000000000|Maximum income allowed
|HRS_PARKED_AVG|2|Average number of hours parked
|PAID_UNPAID_PARK_RATIO|0.5|Paid to unpaid parking ratio 
|FOUR_PLUS_CAR_AVG|4.3|Average number of cars for households with at least four cars 
|ANNUALIZATION|300|Number of days in a year ($)
|ANNUAL_OWNERSHIP_COST|6290|Annual car ownership cost ($)
|HV_TRUCK_FACTOR|2|Heavy-truck factor (passenger car equivalent)
|MED_TRUCK_FACTOR|1.5|Medium-truck factor (passenger car equivalent)
|EMISSIONS_FACTOR|1000000|Emission factor
|SAFETY_FACTOR|1000000|Safety factor
|CO2_COST|55.34|CO2 cost ($) per ton of emissions
|CO_COST|380|CO cost ($) per ton of emissions
|NO_COST|9800|NO cost ($) per ton of emissions
|VOC_COST|7800|
|PM_COST|6500|PM cost ($) per ton of emissions
|PROPERTYD_COST|2600|Property damage cost ($)
|INJURY_COST|75500|Injury cost ($)
|FATALITY_COST|2500000|Fatality cost ($)
|CAR_NOISE_COST|0.0012|Car noise cost ($) per VMT
|TRUCK_NOISE_COST|0.015|Truck noise cost ($) per VMT
|REPORT_ROW_GAP|20|Write the tables every report_row_gap number of rows apart
|**<a name="mapconfigurationsettings">Map Configuration Settings</a>**||
|map_daysim_alt|r'R:\SoundCast\ releases\ TransportationFutures2010\ outputs\ daysim_outputs.h5'|Alternative run output for map comparisons
|hightaz|1530|Max TAZ for mapping
|max_trav_time|30|Threshold travel time for accessibility calculation



