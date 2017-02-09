The following two files (in the master directory) contains primary settings for the model system:
* [input_configuration.py](input_configuration) - model run settings such as data directory, what components to runs, number iterations etc. 
* [emme_configuration.py](emme_configuration) - settings for Emme procedures such as inputs, outputs, time periods, zones etc.

In addition, some model components have seperate confuguration files, as below:
* [daysim_configuration_template.properties](daysim_configuration) - DaySim settings
* [accessibility_configuration.py](accessibility_configuration) - settings for accessibility calculations (`scripts/accessibility`)
* [bike_configuration.py](bike_configuration) - settings for bike model (`scripts/bikes`)
* [truck_configuration.py](truck_configuration) - settings for truck model (`scripts/trucks`)
* calibration_summary_configuration.py - settings for running calibration summaries (`scripts/summarize/calibration`)
* standard_summary_configuration.py - settings for standard summaries such as network validation summary, land use summary, and truck summary (`scripts/summarize/standard`)
* benefit_cost_configuration.py - settings for running the benefit-cost tool (`scripts/summarize/benefit_cost`)

