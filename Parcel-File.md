BKRCast land use file is named as `parcel_urbansim.txt` by default. The parcel file location and default file name are set in [`input_configuration.py`](https://github.com/bellevuewa/BKRCast/blob/master/input_configuration.py#L15). File structure can be found [here](https://github.com/bellevuewa/BKRCast/wiki/Inputs#primary-parcel-file-parcels_urbansimtxt).

Employment data by parcel are ESD data or derived from ESD data, and it is subject to confidential agreement with ESD.  
 
## Data Source
Subject to data availability and horizon year, some or all of the following datasets will be used in assembling a parcel file. 

1. Parcel files (base year and future years) from PSRC
1. Parcel data of Commercial sqft by category and density and number of households, derived from King County Assessor's data (only available for base year)
1. Detailed local estimate of commercial sqft (by category and density) and number of households by parcel provided by partner cities of Bellevue, Kirkland and Redmond.

## How to Assemble a Parcel File
### General Approach
Use an appropriate parcel file from PSRC as the base. Replace jobs in BKR area with local estimates. If the derived King County assessor's data is available, use it to replace PSRC's data. In addition to number of jobs, number of parking stalls and parking rate (both short term and long term) are also needed. Usually PSRC's data is used unless better data is available.  

Local estimate from Bellevue uses commercial sqft instead of number of jobs. The commercial sqft is separated by nine [employment categories](https://github.com/bellevuewa/BKRCast/wiki/Inputs#primary-parcel-file-parcels_urbansimtxt), Each category is further divided by five different densities: VeryLow, Low, Medimium, High, and VeryHigh. Number of jobs by employment category is converted through commercial sqft and conversion rates.  

### Input Files
All input files are text file, except synthetic population file, which is in `H5` format.  

File | Data Source | Purpose  | File Type
-----|-------------|----------|-----------
[Parcel File](https://github.com/bellevuewa/BKRCast/wiki/Inputs#primary-parcel-file-parcels_urbansimtxt)|SoundCast or BKRCast|As base. Data to be carried forward if not replaced by other data| text, separated by ' '
King County derived data|King County|use converted jobs in King County area (except BKR)|csv 
Local commercial sqft estimate |Partner cities|local estimate for its jurisdication|csv
Conversion factors|BKR|to convert sqft to jobs|csv
Subarea adjustment factor|BKR|Conversion factors only consider average condition. Some job centers need to be treated differently. | csv
TAZ adjustment factors|BKR|Certain TAZ may need special treatment due to its unique characteristics.|csv
[Synthetic population](https://github.com/bellevuewa/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5)|BKR or PSRC|Provide number of households by parcel to parcel file|h5

The file assembling is done through a number of Python utility tools. Subject to data availability and horizoon year, exact steps to create a parcel file could be slightly different. Below are major steps for a few scenarios.  

### Base Year Consistent with a PSRC Base Year

### Base Year Inconsistent with PSRC Base Years

### Future Year Consistent with a PSRC Future Year

### Future Year Inconsistent with PSRC Future Years


