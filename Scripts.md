BKRCast uses various python scripts to access Emme software modules and perform data calculations. Most of the scripts reside in the `scripts` folder under the master model directory with some main scripts present in the master model directory itself. 

Here is a list of scripts used in the model system:

|File|Description|
|:----|:--------|
|**Main**|
|run_bkrcast.py|Primary BKRCast run file|
|emme_configuration.py|Emme configuration settings file|
|input_configuration.py|Model configuration settings file|
|input_configuration_simple.py|Model configuration settings file - simple version|
|**Activity-Based Model (DaySim)**|
|daysim_configuration_template.properties|DaySim configuration settings template file|
|`scripts/` popsampler.py|DaySim population sampler
|`scripts/` shadow_pricing_check.py|Checks shadow pricing convergence
|`scripts/network/` daysim_zone_input.py|Creates DaySim inputs: TAZ index file (`TAZIndex.txt`) and park and ride file (`p_r_nodes.csv`)
|`scripts/accessibility/` accessibility.py|Runs accessibility calculations
|`scripts/accessibility/` accessibility_configuration.py|Configuration settings for running the accessibility calculations
|`scripts/utils/` create_node_to_node_index.py|Creates node index file (`node_index_2014.txt`)
|`scripts/utils/` shadow_pricing_check.py|Checks shadow pricing convergence
|`scripts/utils/` update_parking.py|Updates parcel-level parking data
|`scripts/summarize/WriteRoster/` RosterWriter.cs|C# script to write DaySim roster file
|**Other Demand Models**|
|`scripts/bikes/` bike_model.py|Runs bike model
|`scripts/bikes/` bike_configuration.py|Configuration settings for running the bike model
|`scripts/trucks/` truck_model.py|Runs truck model
|`scripts/trucks/` truck_configuration.py|Configuration settings for running the truck model
|`scripts/supplemental/` generation.py|Runs supplemental trip generation
|`scripts/supplemental/` distribution.py|Runs supplemental trip distribution
|**Network Models**|
|`scripts/network/` network_importer.py|Imports network into Emme software database
|`scripts/skimming/` SkimsAndPaths.py|Runs skimming and assignment
|**Calibration and Validation**|
|`scripts/utils/` survey_to_hdf5.R|R script to convert survey data to HDF5 format
|`scripts/` summary_functions.py|Computation functions
|`scripts/summarize/calibration/` calibration_summary_configuration.py|Configuration settings for running the calibration summaries
|`scripts/summarize/calibration/` daysim_summary.py|needed?
|`scripts/summarize/calibration/` get_skims.py|Functions to extract required skim data to data frames
|`scripts/summarize/calibration/` SCsummary.py|Runs calibration summaries that compare DaySim outputs to survey data. The script writes out several summary reports in the outputs folder. 
|`scripts/summarize/calibration/` summary_functions.py|Computation functions
|**Other Summaries**|
|`scripts/summarize/exploratory/` bike_summary.py|Generates bike model output summary
|`scripts/summarize/mapping/` dframe_explorer.py|
|`scripts/summarize/mapping/` map_configuration.py|
|`scripts/summarize/mapping/` run_map.py|
|`scripts/summarize/standard/` daily_bank.py|
|`scripts/summarize/standard/` network_summary.py|Generates network validation summaries in `outputs/network_summary_detailed.xlsx`
|`scripts/summarize/standard/` net_summary_simplify.py|Simplifies network validation summaries created by `outputs/network_summary.py` and outputs `network_summary.xlsx`
|`scripts/summarize/standard/` parcel_summary.py|Generates buffered parcel summaries in `outputs/parcel_summary.xlsx`
|`scripts/summarize/standard/` RegionalCenterSummaries.py|
|`scripts/summarize/standard/` standard_summary_configuration.py|Configuration for standard summaries such as network validation summary, land use summary, and truck summary 
|`scripts/summarize/standard/` summarize_land_use_inputs.py|Summarizes parcels and synthetic population and outputs `outputs/landuse_summary.xlsx`
|`scripts/summarize/standard/` truck_vols.py|Runs truck summary and outputs `outputs/trucks_vol_summary.xlsx`
|**Other**|
|`scripts/` data_wrangling.py|Functions to convert data from one form to another
|`scripts/` EmmeProject.py|Functions to access Emme modules
|`scripts/` logcontroller.py|Create custom logger
|`scripts/archive/` archive.py|needed?
|`scripts/archive/` revive.py|needed?
|`scripts/utils/` 4kTripTables_to_h5.py|needed?
|`scripts/utils/` convert_hhinc_2000_2010.py|Converts household income from 2000$ to 2010$
|`scripts/utils/` h5toDF.py|Converts data in a HDF5 format file to a data frame
|`scripts/summarize/benefit_cost/` benefit_cost.py| Runs benefit-cost tool
|`scripts/summarize/benefit_cost/` benefit_cost_configuration.py|Configuration settings for running the benefit-cost tool








