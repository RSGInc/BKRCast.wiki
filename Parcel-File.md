BKRCast land use file is named as [`parcel_urbansim.txt`](https://github.com/bellevuewa/BKRCast/wiki/File-Formats#primary-parcel-file-parcels_urbansimtxt) by default. The parcel file location and default file name are set in [`input_configuration.py`](https://github.com/bellevuewa/BKRCast/blob/master/input_configuration.py#L15).  

Employment data by parcel are ESD data or derived from ESD data, and it is subject to confidential agreement with ESD.  
 
## Data Source
Subject to data availability and horizon year, some or all of the following datasets will be used in assembling a parcel file. 

1. Parcel files (base year and future years) from PSRC
1. Parcel data of Commercial sqft by category and density and number of households, derived from King County Assessor's data (only available for base year)
1. Detailed local estimate of commercial sqft (by category and density) and number of households by parcel provided by partner cities of Bellevue, Kirkland and Redmond.  

If employment data is provided by local jurisdiction, we can replace the PSRC's job estimate with the local estimate.

## How to Assemble a Parcel File from SQFT Data
### General Approach
Use an appropriate parcel file from PSRC as the base. Replace jobs in BKR area with local estimates. If the derived King County assessor's data is available, use it to replace PSRC's data. In addition to number of jobs, number of parking stalls and parking rate (both short term and long term) are also needed. Usually PSRC's data is used unless better data is available.  

Local estimate from Bellevue uses commercial sqft instead of number of jobs. The commercial sqft is separated by nine [employment categories](https://github.com/bellevuewa/BKRCast/wiki/File-Formats#primary-parcel-file-parcels_urbansimtxt), Each category is further divided by five different densities: VeryLow, Low, Medimium, High, and VeryHigh. Number of jobs by employment category is converted through commercial sqft and conversion rates.  

### Input Files
All input files are text file, except synthetic population file, which is in `H5` format.  

File | Data Source | Purpose  | File Type
-----|-------------|----------|-----------
[Parcel File](https://github.com/bellevuewa/BKRCast/wiki/File-Formats#primary-parcel-file-parcels_urbansimtxt)|SoundCast or BKRCast|As base. Data will be carried forward if not replaced by other data| text, separated by ' '
King County derived data|King County|use converted jobs in King County area (except BKR)|csv 
Local commercial sqft estimate |Partner cities|local estimate for its jurisdication|csv
Conversion factors|BKR|to convert sqft to jobs|csv
Subarea adjustment factor|BKR|Conversion factors only consider average condition. Some job centers need to be treated differently. | csv
TAZ adjustment factors|BKR|Certain TAZ may need special treatment due to its unique characteristics.|csv
[Synthetic population](https://github.com/bellevuewa/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5)|BKR or PSRC|Provide number of households by parcel to parcel file|h5

The file assembling is done through a number of Python utility tools. Subject to data availability and horizoon year, exact steps to create a parcel file could be slightly different. Below are major steps for a few scenarios.  

### BKRCast Base Year Consistent with a PSRC Base Year
If a BKRCast base year is consistent with PSRC's base year, request parcel file ([`parcels_urbansim.txt`](https://github.com/bellevuewa/BKRCast/wiki/Inputs#primary-parcel-file-parcels_urbansimtxt)) and synthetic population ([`hhs_and_persons.h5`](https://github.com/bellevuewa/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5)) file from PSRC. Follow the steps below to assemble a base year parcel file.  
1. Run [`Convert_PSRC_TAZ_to_BKRCastTAZ_in_parcel.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/PSRC2BKR/Convert_PSRC_TAZ_to_BKRCastTAZ_in_parcel.py) on the PSRC parcel file to convert PSRC TAZ to BKRCast TAZ.
1. Run [`Convert_PSRC_TAZ_to_BKRCastTAZ_pop.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/PSRC2BKR/Convert_PSRC_TAZ_to_BKRCastTAZ_pop.py) on the PSRC synthetic population to convert PSRC TAZ to BKRCast TAZ.
1. Run [`replace_kingcounty_sqft_with_local_estimate.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/LandUse/replace_kingcounty_sqft_with_local_estimate.py) on King County Assessor's data to replace a subset of KCA data with local estimate.
1. Run[`UpdateParcelFileByParcel.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/UpdateParcelFileByParcel.py) to assemble final parcel file for BKRCast.  

### BKRCast Base Year Inconsistent with PSRC Base Years
If BKRCast base year is inconsistent with PSRC's base year, follow these steps.  
1. Request parcel file ([`parcels_urbansim.txt`](https://github.com/bellevuewa/BKRCast/wiki/File-Formats#primary-parcel-file-parcels_urbansimtxt) for two different PSRC's horizon year so that BKRCast base year is in between. Run [`Convert_PSRC_TAZ_to_BKRCastTAZ_in_parcel.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/PSRC2BKR/Convert_PSRC_TAZ_to_BKRCastTAZ_in_parcel.py) on the PSRC parcel files to convert PSRC TAZ to BKRCast TAZ.
1. Run PopulationSim to create synthetic population for the base year.
1. Run [`Interpolate_parcel_files.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/LandUse/Interpolate_parcel_files.py) on the two converted parcel files to generate an interpolated parcel file that is consistent with BKRCast base year.
1. Run [`replace_kingcounty_sqft_with_local_estimate.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/LandUse/replace_kingcounty_sqft_with_local_estimate.py) on King County Assessor's data to replace a subset of KCA data with local estimate.
1. Run[`UpdateParcelFileByParcel.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/UpdateParcelFileByParcel.py) to assemble final parcel file for BKRCast. 
1. (optional)[`restore_parking_cost.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/LandUse/restore_parking_cost.py) to restore parking information (number of stalls and cost for short term and long term) to a particular model year settings.

### Create Parcel File for Concurrecy
1. Clean the permit dataset. There is no tool to automate file cleaning so far. A few things are highlighted:
  * PIN could be duplicated.
  * PSRC_ID is missing. Need to run GIS to map PIN to PSRC_ID.
  * Some permit data will replace existing land use, while others are incremental.
2. Run [`prepare_household_for_concurrency.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/SyntheticPopulation/Prepare_household_for_concurrency.py). This could have been done when creating synthetic population for concurrecy.  
![Prepare_household_for_concurrency](images/Prepare_household_for_concurrency.png)
3. Run [`replace_kingcounty_sqft_with_local_estimate.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/LandUse/replace_kingcounty_sqft_with_local_estimate.py).  
![replace_kingcounty_sqft_with_local_estimate](images/replace_kingcounty_sqft_with_local_estimate.png)
4. Run [`UpdateParcelFilebyParcel.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/UpdateParcelFileByParcel.py) to assemble final parcel file.  
![UpdateParcelFileByParcel](images/UpdateParcelFileByParcel.png)

## How to Assemble a Parcel File from Employment Data
## General Approach
This approach is much more straightforward. Starting from the PSRC parcel file, replace its number of jobs with job estimate from local jurisdiction. At the end, we need to transfer number of households data from synthetized population to the parcel file. If necessary, the parking cost needs to be adjusted as well.

### Input Files
All input files are text file, except synthetic population file, which is in `H5` format.  

File | Data Source | Purpose  | File Type
-----|-------------|----------|-----------
[Parcel File](https://github.com/bellevuewa/BKRCast/wiki/File-Formats#primary-parcel-file-parcels_urbansimtxt)|SoundCast or BKRCast|As base. Data will be carried forward if not replaced by other data| text, separated by ' '
[Synthetic population](https://github.com/bellevuewa/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5)|BKR or PSRC|Provide number of households by parcel to parcel file|h5
Job estimate from local jurisdiction|Local jurisdiction|This data will replace PSRC's job estimate. | text file, separated by ','

### Base Year and Future Year Parcels
The step-by-step procedure of creating a parcel file for base year or future year scenario is identical. The differences are input files.  
1. Run [`prepare_land_use_step_1.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/LandUse/prepare_land_use_step_1.py).
This script will retrieve jobs and sqft data from land use file provided by local jurisdiction and save them to different data files.  
![prepare_land_use_step_1_py.png](images/prepare_land_use_step_1_py.png)
2. Run [`interpolate_parcel_file2.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/LandUse/Interpolate_parcel_files2.py), if the base year is not consistent with PSRC's base year.
This script will generate a `parcels_urbansim.txt` by interpolating PSRC's base year and future year parcel files. We do not need to run this script if base year happens to be consistent with PSRC's base year.  
![interpolate_parcel_file2_py.png](images/interpolate_parcel_file2_py.png)
3. Run [`restore_parking_cost.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/LandUse/restore_parking_cost.py).
This script will set the parking cost to a source parcel file.  
![restore_parking_cost_py.png](images/restore_parking_cost_py.png)
4. Run [`replace_parcel_columns_with_new_tables.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/LandUse/replace_parcel_columns_with_new_tables.py).
This script will replace PSRC's job estimate with estimate from local jurisdiction.  
![replace_parcel_columns_with_new_tables_py.png](images/replace_parcel_columns_with_new_tables_py.png)
5. Run [`sync_population_to_parcel.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/LandUse/sync_population_to_parcel.py).
This script will copy number of households per parcel from synthetic population to the parcel file.  
![sync_population_to_parcel_py.png](images/sync_population_to_parcel_py.png)
