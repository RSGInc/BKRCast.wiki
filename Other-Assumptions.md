# Cost Assumptions

## [Auto Vehicle Operating Cost](https://github.com/bellevuewa/BKRCast/blob/c2d84df4bce5479591c0d2e3af3a71f4b9fdfc6d/emme_configuration.py#L203)
It is assumed to be constant over time at 16.75 cents/mile (in 2014$). This value is used in supplemental and truck models.

## Value of Time
In daysim, the following value of time are defined in its configuration file. They are assumed to be constant over time.  

`VotVeryLowLow = 13.07 `  
`VotLowMedium = 26.14 `  
`VotMediumHigh = 32.67 `  
`VotHighVeryHigh = 43.56`  

In addition, another VOT is defined in `emme_configuration.py`.  
`avotda = 0.0303`  
This value is used in supplemental and truck models.

