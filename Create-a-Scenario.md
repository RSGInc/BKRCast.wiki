The BKRCast model can be updated to reflect changes in existing conditions such as transportation infrastructure, land use, and household/person socioeconomics. The following list represents several example change scenarios:

* [Network Changes](https://github.com/RSGInc/BKRCast/wiki/Create-a-Scenario#network-changes)
* [Employment Change](https://github.com/RSGInc/BKRCast/wiki/Create-a-Scenario#employment-change)
* [Population Change](https://github.com/RSGInc/BKRCast/wiki/Create-a-Scenario#population-change)
* [Update Model Coefficients](https://github.com/RSGInc/BKRCast/wiki/Create-a-Scenario#update-model-coefficients)
* [Adding/Splitting a Zone](https://github.com/RSGInc/BKRCast/wiki/Create-a-Scenario#addingsplitting-a-zone)
* [Update Synthetic Population](https://github.com/RSGInc/BKRCast/wiki/Create-a-Scenario#update-synthetic-population)

## Network Changes
Changes to the highway or transit network can be reflected in the BKRCast model by editing the networks in an Emme environment and then exporting the networks in a format used in the model system. 

For example, the highway network could experience an increase or decrease in the number of roads. Additionally, the attributes of these roads could change, including the number of lanes, speed, and availability of HOV lanes. The transit network could also receive additional transit service or transit stops, in addition to route modifications, fare updates, and  headway updates, among other changes. One or more of the following network-related files should be updated depending on the nature of network change:

|Name|Highway|Transit|Description|
|:----|:-----:|:-----:|:-----|
|`inputs/networks/`[tod]_roadway.in|x| |Roadway network file by time of day (tod): am, md, pm, ni
|`inputs/networks/`[tod]_linkshape.in|x| |Roadway network shape by time of day (tod): am, md, pm, ni
|`inputs/networks/`[tod]_transit.in| |x|Transit network file by time of day (tod): am, md, pm, ni
|`inputs/networks/`[tod]_turns.in|x| |Turns network file by time of day (tod): am, md, pm, ni
|`inputs/networks/`vehicles.txt| |x|List of transit vehicles and characteristics
|`inputs/networks/`modes.txt|x|x|List of modes and their characteristics
|`inputs/networks/`sc_headways.csv| |x|Transit headways by route and time period
|`inputs/networks/rdly/`[tod]_rdly.txt|x| |Road delays by time of day (tod): am, md, pm, ni
|`inputs/networks/fixes/`[tod]_roadway.in|x| |Roadway network changes for ferries by time of day (tod): am, md, pm, ni; these files provide additional network changes
|`inputs/accessibility/`transit_stops_2014.csv| |x|A list of transit stops with submode flags; the file is structured as: light_rail, commuter_rail, brt, ferry, bus, express, x_coord (feet), y_coord (feet)

The DaySim input file `inputs/p_r_nodes.csv` should be updated if network changes resulted in changes to park-and-ride locations. The details of the fields in the file are provided [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#park-and-ride-nodes-p_r_nodescsv) 

## Employment Change
Some BKRCast model areas may experience growth/decline in employment due to increase/decrease in business establishments or other reasons. In addition, the distribution of employment types could change. The following DaySim input file should be updated to reflect these changes: 

* Primary parcel file (`parcels_file_folder/`parcels_urbansim.txt)

Make sure to check the `taz_p` field if PSRC provides the parcel file used for the update. This is because the file must first be converted to the BKRCast TAZ system if it is based on the SoundCast TAZ system. A utility script `psrc2bkr_parcel.py` can be used for this conversion.

Confirm that `run_accessibility_calcs=True` is in the input configuration file ([input_configuration.py](https://github.com/RSGInc/BKRCast/blob/master/input_configuration.py)) after updating the primary parcel file and before starting a model run.

## Population Change
Population in the BKRCast model region is likely to increase in the future. However, population in the model region may not increase in a geographically proportionate manner. A change in employment may also alter the existing geographic distribution of the population. The following two input files should be updated to accommodate a change in population in the model region:

* Primary parcel file (`parcels_file_folder/`parcels_urbansim.txt)
* [Synthetic population] (https://github.com/RSGInc/BKRCast/wiki/Create-a-Scenario#update-synthetic-population) 
   (`inputs/`hh_and_persons.h5)

Before starting a new model run, confirm that `run_accessibility_calcs=True` is in the input configuration file ([input_configuration.py](https://github.com/RSGInc/BKRCast/blob/master/input_configuration.py)).

## Update Model Coefficients
The BKRCast model system may need to be calibrated and validated with new datasets (when these become available) to further improve the representation of regional travel patterns. Calibration of the resident travel pattern will produce updated DaySim coefficient files. For more information about how to calibrate DaySim visit the [calibration & Validation] (https://github.com/RSGInc/BKRCast/wiki/Calibration-&-Validation) page.The updated coefficients files should be replaced in the [coefficients folder](https://github.com/RSGInc/BKRCastInputs/tree/master/inputs/coefficients) under the inputs directory.

Descriptions of the coefficient files are provided [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#coefficients).

## Adding/Splitting a Zone
A future scenario may require modifying existing zones in the BKRCast model system. The modifications may include splitting an existing zone into multiple zones or merging several zones into one. These changes would result in new zone labels and zonal attributes for the affected zones. The affected zones should be updated or added to the model system, which requires updates to the following model inputs:   

* **Primary parcel file** (`urbansim_parcels.txt`). Update zone correspondence (`taz_p`) of the parcels residing in the affected zones. It is assumed that a zone is split along the parcel edges, which means that no parcel would correspond to more than one zone. Details of the parcel file are [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#primary-parcel-file-parcels_urbansimtxt).

* **Zone index file** (`TAZIndex.txt`). Update zone IDs and corresponding fields in the zone index file. This file is an input to DaySim and indicates which zone numbers are valid. Details of the zone index file are [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#zone-file-tazindextxt).

* **Synthetic population** (`hh_and_persons.h5`). Update household zone (`hhtaz`) in HOUSEHOLD and usual work location (`pwtaz`) and usual school location (`pstaz`) in PERSON for the households and persons in the affected zones. The synthetic population file is an input to DaySim and provides population (households and persons) characteristics of the model region. Details of the synthetic population file are [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5).

* **Zone to district correspondence** (`TAZ_District_CrossWalk.csv`). Update/add the zone IDs and corresponding districts in the correspondence file for the affected zones. This file is used in the popsampler process to identify zones corresponding to a district. Details of the zone index file are [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#zone-to-district-correspondence-taz_district_crosswalkcsv).

* **Intrazonal files**. The following intrazonal-related files should be updated to reflect the affected zones.
  * _Origin terminal times_ (`origin.tt`). Update/add terminal times at the affected origin zones.
  * _Destination terminal times_ (`destination.tt`). Update/add terminal times at the affected destination zones.
  * _Zone area_ (`taz_acres.in`). Update/add zones and corresponding areas for the affected zones.

  Details of the intrazonal files are provided [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#intrazonals).

* **Truck files**. Several truck files should be updated to reflect the affected zones in the truck model. 
  * _Zone partitions_ (`district19_ga.ens`). Update/add zone partition for the affected zones.
  * _Zonal data_ (`tazdata.in`). Update land-use variables (households by income, employment, group quarter population, college [full-time] enrollment) for the affected zones.
  * _Household empoyment data_ (`hhemp.in`). Update/add household and employment data for the affected zones.
  * _Truck shares_ (`agshar.in`, `equipshar.in`, `minshar.in`, `prodshar.in`, `tcushar.in`, `whlshar.in`). Update/add employment shares by industry type for the affected zones.
  * _External trips_ (`medium_trucks_ee.in`, `medium_trucks_ie.in`, `medium_trucks_ei.in`, `heavy_trucks_ee.in`, `heavy_trucks_ie.in`, `heavy_trucks_ei.in`). Update/add internal-external trips by truck type (medium or heavy) for the affected zones, if applicable.

   Details of the truck files are provided [here](https://github.com/RSGInc/BKRCast/wiki/Inputs#trucks).
 
## Update Synthetic Population
As mentioned before, BKRCast is based on PSRC's SoundCast and most of the inputs to BKRCast are borrowed from PSRC. The synthetic population is also generated and provided by PSRC. 

### Proces
The generation of the synthetic population consists of the following sequential steps:

**Step 1. Create Synthetic Population**

PSRC's has a population synthesizer called PopGen that used various inputs to generate a list of households and persons. The population synthesizer needs following inputs:

  * PUMS seed data
  * various controls at controlled geographies (block group, tract, and county)
  * configuration settings

The synthesizer produces two outputs: households file and persons file.

**Step 2. Create Existing Parcel Usage**

Use Assessor's records to generate existing parcel usage. In this step, each building is assigned to a record in the parcels table. This step produces two outputs: parcels file and buildings file.

**Step 3. Format Synthesizer Outputs**

This step reformats the outputs of Step 1 (synthetic population) in a format that is accepted in UrbanSim (Step 4).

**Step 4. Parcelize Population**

This step uses UrbanSim to assign households (Step 1) to buildings (Step 2), thus placing all households and persons to a parcel. The parcel assignment is done for each target geography in the base year - each of the 2,770 Block Groups in the Central Puget Sound Region. In addition to the outputs from Step 1 and Step 2, other inputs (mainly household location choice model specification and coefficients) are needed as well.

**Step 5. Format Outputs**

The outputs from UrbanSim (Step 4) are reformatted and converted to DaySim HDF5 format. The HDF5 format file is an input to BKRCast.

### Update Population

As the process of (re)generating the synthetic population is a long and complex process, here are a few alternatives for updating the synthetic population for BKRCast:

**Move Households by Editing the Final Output**

If a user already knows where to move households from and where to, then this could be done simply by editing the HDF5 file (hhs_and_persons.h5) that is an input to BKRCast. The user can manually select households (based on judgment) and change corresponding parcel ids to the desired parcel ids.

**Add Households by Editing the Output of Parcelization**

If a user needs to add households, then first additional households need to be identified (based on judgment). The new households then should be added to the outputs of Parcelization with new household id and corresponding person records. Next new households should be assigned with new parcel ids. In the end, the files should be converted (Step 5) to a format that is compatible in BkRCast.
 
**Allocating Households to Parcels**

This is an alternative to above two methods. In this a user can create a process to allocated households generated by population synthetizer to parcels. This will replace the parcelizer related steps (Step 3 and Step 4) above. The below are some instructions on how to do the allocation:

* Add columns to the parcel file which contains the number of single-family and multi-family residential units- this information is provided by PSRC. 
* Add a column to the parcel file which contains the ID of the block group (use a GIS overlay to figure this out)
* Create a script that would do the following for each block group: 
  * For each parcel that has single family units, assign the equivalent number of households from the synthesizer results.  While doing so, keep track of the households that have already been placed throughout this process. 
  * Once single family is finished, distribute the remaining households based on the distribution of multi-family units: 
    * For example, block group 1 has parcel A with 15 units (75%) and Parcel B with 5 units (25%)
    * Assign 75% of the remaining households in block group 1 to Parcel A and 15% to Parcel B.
  * After the allocation is finished, format the results to DaySim HDF5 format. 

After updating the population (using one of the three methods listed above), the user would need to make updates to the parcel file (parcel_urbansim.txt) as well to reflect the consistent number of households in each parcel.

**Important Note:**

If SoundCast's zone system is used in re-generating the population, then the final HDF5 file would need to be updated to reflect BKRCast zone system. The following script under [Soundcast to  BKRCast](https://github.com/RSGInc/BKRCast/wiki/SoundCast-to-BKRCast) can be utilized for this purpose: [psrc2bkr_hhs.py](https://github.com/RSGInc/BKRCast/wiki/SoundCast-to-BKRCast#psrc2bkr_hhspy)
