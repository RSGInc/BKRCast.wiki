BKRCast uses various python scripts to access Emme software modules and perform data calculations. Here is a list of scripts used in the model system:

|Name|Directory|Description|
|:----|:--------|:-------|
|data_wrangling.py|`scripts`|
|EmmeProject.py|`scripts`|
|logcontroller.py|`scripts`|
|popsampler.py|`scripts`|
|shadow_pricing_check.py|`scripts`|
|summary_functions.py|`scripts`|
|accessibility.py|`scripts/accessibility`|Runs accessibility calculations
|accessibility_configuration.py|`scripts/accessibility`|Configuration settings for running the accessibility calculations
|archive.py|`scripts/archive`|
|revive.py|`scripts/archive`|
|bike_model.py|`scripts/bikes`|Runs bike model
|bike_configuration.py|`scripts/bikes`|Configuration settings for running the bike model
|daysim_zone_input.py|`scripts/network`|
|network_importer.py|`scripts/network`|Imports network into Emme software database
|SkimsAndPaths.py|`scripts/skimming`|Runs skimming and assignment
|generation.py|`scripts/supplemental`|Runs supplemental trip generation
|distribution.py|`scripts/supplemental`|Runs supplemental trip distribution
|truck_model.py|`scripts/trucks`|Runs truck model
|truck_configuration.py|`scripts/trucks`|Configuration settings for running the truck model
|4kTripTables_to_h5.py|`scripts/utils`|
|convert_hhinc_2000_2010.py|`scripts/utils`|
|create_node_to_node_index.py|`scripts/utils`|
|h5toDF.py|`scripts/utils`|Converts data in a HDF5 format file to a data frame
|shadow_pricing_check.py|`scripts/utils`|
|update_parking.py|`scripts/utils`|
|survey_to_hdf5.R|`scripts/utils`|
|RosterWriter.cs|`scripts/summarize/WriteRoster`|C# script to write DaySim roster file
|benefit_cost.py|`scripts/summarize/benefit_cost`| Runs benefit-cost tool
|benefit_cost_configuration.py|`scripts/summarize/benefit_cost`|Configuration settings for running the benefit-cost tool
|calibration_summary_configuration.py|`scripts/summarize/calibration`|
|daysim_summary.py|`scripts/summarize/calibration`|
|get_skims.py|`scripts/summarize/calibration`|
|SCsummary.py|`scripts/summarize/calibration`| Runs calibration summaries that compare DaySim outputs to survey data. The script writes out several summary reports in the outputs folder. 
|summary_functions.py|`scripts/summarize/calibration`|
|bike_summary.py|`scripts/summarize/exploratory`|Generates bike model output summary
|dframe_explorer.py|`scripts/summarize/mapping`|
|map_configuration.py|`scripts/summarize/mapping`|
|run_map.py|`scripts/summarize/mapping`|
|daily_bank.py|`scripts/summarize/standard`|
|net_summary_simplify.py|`scripts/summarize/standard`|
|network_summary.py|`scripts/summarize/standard`|
|parcel_summary.py|`scripts/summarize/standard`|
|RegionalCenterSummaries.py|`scripts/summarize/standard`|
|standard_summary_configuration.py|`scripts/summarize/standard`|
|summarize_land_use_inputs.py|`scripts/summarize/standard`|
|truck_vols.py|`scripts/summarize/standard`|






