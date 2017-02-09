BKRCast uses various python scripts to access Emme software modules and perform data calculations. Here is a list of scripts used in the model system:

|Name|Directory|Description|
|:----|:--------|:-------|
|**Main**|
|run_bkrcast.py|Master|Primary BKRCast run file|
|emme_configuration.py|Master|Emme configuration settings file|
|input_configuration.py|Master|Model configuration settings file|
|input_configuration_simple.py|Master|Model configuration settings file - simple version|
|**Activity-Based Model (DaySim)**|
|daysim_configuration_template.properties|Master|DaySim configuration settings template file|
|popsampler.py|`scripts`|DaySim population sampler
|shadow_pricing_check.py|`scripts`|Checks shadow pricing convergence
|daysim_zone_input.py|`scripts/network`|Creates DaySim inputs: TAZ index file (`TAZIndex.txt`) and park and ride file (`p_r_nodes.csv`)
|accessibility.py|`scripts/accessibility`|Runs accessibility calculations
|accessibility_configuration.py|`scripts/accessibility`|Configuration settings for running the accessibility calculations
|create_node_to_node_index.py|`scripts/utils`|Creates node index file (`node_index_2014.txt`)
|shadow_pricing_check.py|`scripts/utils`|Checks shadow pricing convergence
|update_parking.py|`scripts/utils`|Updates parcel-level parking data
|RosterWriter.cs|`scripts/summarize/WriteRoster`|C# script to write DaySim roster file
|**Other Demand Models**|
|bike_model.py|`scripts/bikes`|Runs bike model
|bike_configuration.py|`scripts/bikes`|Configuration settings for running the bike model
|truck_model.py|`scripts/trucks`|Runs truck model
|truck_configuration.py|`scripts/trucks`|Configuration settings for running the truck model
|generation.py|`scripts/supplemental`|Runs supplemental trip generation
|distribution.py|`scripts/supplemental`|Runs supplemental trip distribution
|**Network Models**|
|network_importer.py|`scripts/network`|Imports network into Emme software database
|SkimsAndPaths.py|`scripts/skimming`|Runs skimming and assignment
|**Calibration and Validation**|
|survey_to_hdf5.R|`scripts/utils`|R script to convert survey data to HDF5 format
|summary_functions.py|`scripts`|Computation functions
|calibration_summary_configuration.py|`scripts/summarize/calibration`|Configuration settings for running the calibration summaries
|daysim_summary.py|`scripts/summarize/calibration`|needed?
|get_skims.py|`scripts/summarize/calibration`|Functions to extract required skim data to data frames
|SCsummary.py|`scripts/summarize/calibration`| Runs calibration summaries that compare DaySim outputs to survey data. The script writes out several summary reports in the outputs folder. 
|summary_functions.py|`scripts/summarize/calibration`|Computation functions
|**Other Summaries**|
|bike_summary.py|`scripts/summarize/exploratory`|Generates bike model output summary
|dframe_explorer.py|`scripts/summarize/mapping`|
|map_configuration.py|`scripts/summarize/mapping`|
|run_map.py|`scripts/summarize/mapping`|
|daily_bank.py|`scripts/summarize/standard`|
|network_summary.py|`scripts/summarize/standard`|Generates network validation summaries in `outputs/network_summary_detailed.xlsx`
|net_summary_simplify.py|`scripts/summarize/standard`|Simplifies network validation summaries created by `outputs/network_summary.py` and outputs `network_summary.xlsx`
|parcel_summary.py|`scripts/summarize/standard`|Generates buffered parcel summaries in `outputs/parcel_summary.xlsx`
|RegionalCenterSummaries.py|`scripts/summarize/standard`|
|standard_summary_configuration.py|`scripts/summarize/standard`|Configuration for standard summaries such as network validation summary, land use summary, and truck summary 
|summarize_land_use_inputs.py|`scripts/summarize/standard`|Summarizes parcels and synthetic population and outputs `outputs/landuse_summary.xlsx`
|truck_vols.py|`scripts/summarize/standard`|Runs truck summary and outputs `outputs/trucks_vol_summary.xlsx`
|**Other**|
|data_wrangling.py|`scripts`|Functions to convert data from one form to another
|EmmeProject.py|`scripts`|Functions to access Emme modules
|logcontroller.py|`scripts`|Create custom logger
|archive.py|`scripts/archive`|needed?
|revive.py|`scripts/archive`|needed?
|4kTripTables_to_h5.py|`scripts/utils`|needed?
|convert_hhinc_2000_2010.py|`scripts/utils`| Converts household income from 2000$ to 2010$
|h5toDF.py|`scripts/utils`|Converts data in a HDF5 format file to a data frame
|benefit_cost.py|`scripts/summarize/benefit_cost`| Runs benefit-cost tool
|benefit_cost_configuration.py|`scripts/summarize/benefit_cost`|Configuration settings for running the benefit-cost tool








