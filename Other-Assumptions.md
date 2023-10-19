# Cost Assumptions

## Auto Vehicle Operating Cost
Auto vehicle Operating Cost are defined in multiple places for different purposes. It would be nice to have it defined in a central location.  

variable_name | where defined | purpose | value
--------------|---------------|---------|-----
autoop | [`mode_choice_parameters.csv`](https://github.com/bellevuewa/BKRCast/blob/develop/inputs/model/supplemental/mode_choice_parameters.csv) | supplemental module | 16.75 (cents/mile) in 2014$
autoop | [`emme_configuration.py`](https://github.com/bellevuewa/BKRCast/blob/develop/emme_configuration.py) | supplemental | 16.75 (cents/mile) in 2014$
PathImpedance_AutoOperatingCostPerMile | [`daysim_configuration.properties`](https://github.com/bellevuewa/BKRCast/blob/develop/daysim_configuration_template.properties)|daysim|$0.36 on or after year 2044, otherwise $0.20

## Value of Time
In daysim, the following value of time are defined in its [configuration file](https://github.com/bellevuewa/BKRCast/blob/2d7bbc8cdd6bc395ea8cc1d7dcc3cab36ed43480/daysim_configuration_template.properties#L44). They are assumed to be constant over time.  

`VotVeryLowLow = 13.07 `  
`VotLowMedium = 26.14 `  
`VotMediumHigh = 32.67 `  
`VotHighVeryHigh = 43.56`  

In addition, another VOT is defined in `emme_configuration.py`.  
`avotda = 0.0303`  
This value is used in supplemental distribution.  

Supplemental module has its own VOT values defined in [`mode_choice_parameters.csv`](https://github.com/bellevuewa/BKRCast/blob/develop/inputs/model/supplemental/mode_choice_parameters.csv). 