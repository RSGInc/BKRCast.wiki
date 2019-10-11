BKRCast land use file is named as `parcel_urbansim.txt` by default. The parcel file location and default file name are set in [`input_configuration.py`](https://github.com/bellevuewa/BKRCast/blob/master/input_configuration.py#L15). File structure can be found [here](https://github.com/bellevuewa/BKRCast/wiki/Inputs#primary-parcel-file-parcels_urbansimtxt).

Employment data by parcel are ESD data or derived from ESD data, and it is subject to confidential agreement with ESD.  
 
## Data Source
Subject to data availability and horizon year, some or all of the following datasets will be used in assembling a parcel file. 

1. Parcel files (base year and future years) from PSRC
1. Parcel data of Commercial sqft by category and density and number of households, derived from King County Assessor's data (only available for base year)
1. Detailed local estimate of commercial sqft (by category and density) and number of households by parcel provided by partner cities of Bellevue, Kirkland and Redmond.

## How to Assemble a Parcel File
### General Approach
Use an appropriate parcel file from PSRC as the base. Replace jobs in BKR area with local estimates. 
Subject to data availability and horizoon year, exact steps to create a parcel file could be slightly different. Below are major steps for a few scenarios.



