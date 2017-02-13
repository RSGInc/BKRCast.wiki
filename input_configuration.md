The model settings available in `input_configuration.py` are listed below:

|Setting|Value|Description|
|-------|-----|-----------|
|base_year|'2014'|Base year|
|scenario_name|'2014'|Scenario name|
|daysim_code|'[working_folder]/daysim_2016'|Path of the folder with DaySim executable|
|master_project|'LoadTripTables'|Master project name|
|main_inputs_folder|'[working_folder]/inputs'|Path of the inputs folder|
|base_inputs|main_inputs_folder + scenario_name|
|run_update_parking|False|Flag to update parking. Set to `True` if new parking data or a future-year scenario|
|run_convert_hhinc_2000_2010|False|Flag to convert household income from 2000 dollars to 2010 dollars. Set to `True` if running year 2010 scenario and using year 2000 household data|
|run_accessibility_calcs|True| Flag to run accessibility (parcel buffering) calculations. Set to `True` if an updated primary parcel file with new land use data|
|run_copy_daysim_code|True|Flag to copy DaySim code to the DaySim directory used in the model|
|run_setup_emme_project_folders|True|Flag to set up Emme project folders|
|run_setup_emme_bank_folders|True|Flag to set up Emme bank folder|
|run_copy_large_inputs|False|Flag to copy large inputs to appropriate directories. Set to `True` if scenario inputs are stored in `based_inputs` folder|
|run_copy_seed_supplemental_trips|True|Flag to copy seed supplemental trips. Generally set to True unless you already have trips under `outputs/supplemental`|
|run_import_networks|True|Flag to import network|
|run_copy_seed_skims|False|Flag to copy seed skims|
|create_no_toll_network|True|Flag to create no toll network|
|run_skims_and_paths_seed_trips|True|Flag to run skimming and assignment using seed DaySim trips|
|should_build_shadow_price|True|Flag to build shadow prices|
|run_skims_and_paths|True|Flag to run skimming and assignment|
|run_truck_model|True|Flag to run truck model|
|run_supplemental_trips|True|Flag to run supplemental trips model|
|run_daysim|True|Flag to run DaySim|
|run_accessibility_summary|True|Flag to run accessibility summaries|
|run_network_summary|True|Flag to run network summaries|
|run_bkrcast_summary|True|Flag to run BKRCast demand (DaySim) summaries|
|run_create_daily_bank|False|Flag to create daily bank|
|run_ben_cost|True|Flag to run benefit cost analysis|
|run_truck_summary|True|Flag to run truck summaries|
|run_daysim_report|True|Flag to run general DaySim report|
|run_day_pattern_report|True|Flag to run day pattern report|
|run_mode_choice_report|True|Flag to run mode choice report|
|run_dest_choice_report|True|Flag to run destination choice report|
|run_long_term_report|True|Flag to run long term choice report|
|run_time_choice_report|True|Flag to run time choice report|
|run_district_summary_report|True|Flag to run district summaries|
|run_landuse_summary|True|Flag to run landuse summaries|
|pop_sample|[10, 2, 1]|DaySim population sampling rate by feedback loop, used in pop sampler|
|sampling_option|1|District sampling option to be picked from five options available in pop_sample_district below.
|pop_sample_district|{'BKR':[1,4,4,2,2], 'Seattle':[1,0.50,0.25,0.50,0.25], 'Rest of King':[1,0.20,0.10,0.20,0.10], 'Pierce':[1,0.10,0.05,0.10,0.05], 'Snohomish':[1,0.10,0.05,0.10,0.05], 'Kitsap':[1,0.10,0.05,0.10,0.05]}|Five population sampling options. each column represent an option|
|zone_district_file|TAZ_District_CrossWalk.csv|Zone to district correspondence|
|taz_sample_rate_file|taz_sample_rate.txt|Sample rate by zone - intermediate output|
|max_iterations_list|[10, 100, 100]|Assignment iterations by feedback loop|
|min_pop_sample_convergence_test|10|
|shadow_work|[2, 1, 1]|
|shadow_con|30|%RMSE for shadow pricing to consider being averaged
|run_tableau_db|False|Flag to run Tableau software to generate summaries|
|parcel_decay_file|'inputs/buffered_parcels.dat'|Buffered parcel file|
|main_log_file|bkrcast_log.txt|Main log file|
|network_summary_files|['5to9_transit', '9to15_transit','counts_output', 'network_summary']|Network summary files
|good_thing|["cookie", "run", "puppy", "seal sighting",  "beer", "snack", "nap", "venti cinnamon dolce latte"]|List of strings to print out at the end of a successful run|
|commonly_missing_files|['buffered_parcels.dat', 'tazdata.in']|Files that are usually missing|
|h5_results_file|'outputs/daysim_outputs.h5'|Filename for daysim output in HDF5 format|
|h5_results_name|'DaysimOutputs'|Name of the output|
|h5_comparison_file|'scripts/summarize/inputs/ calibration/ survey.h5'|Data in HDF5 format to compare with the model|
|h5_comparison_name|'Survey'|Name of the data|
|guidefile|'scripts/summarize/inputs/ calibration/ CatVarDict.xlsx'|
|districtfile|'scripts/summarize/inputs/ calibration/ TAZ_TAD_County.csv'|Zone to district and county correspondence
|report_output_location|'outputs'|Location to output reports|
|bc_outputs_file|'outputs/BenefitCost.xlsx'|Output of the benefit cost analysis|
