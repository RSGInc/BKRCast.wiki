The folder `psrc_to_bkrcast_scripts` provides python scripts that are used to convert SoundCast data to BKRCast format. These scripts are not run part of a model run, rather used, if required, to convert a data in SoundCast format to BKRCast zone system. 

Here is a list of scripts available in the folder:

|Name|Description|
|----|-----|
|psrc2bkr_trucks.py|Updates zones in truck inputs (`inputs/trucks`): `trucks.in`, `special_gen_light_trucks.in`, `special_gen_medium_trucks.in`, `medium_trucks_ei.in`, `medium_trucks_ie.in`, `medium_trucks_ee.in`, `heavy_trucks_ei.in`, `heavy_trucks_ie.in`, `heavy_trucks_ee.in`, `special_gen_heavy_trucks.in`, `agshar.in,minshar.in`, `prodshar.in`, `equipshar.in`, `tcushar.in`, `whlsshar.in`, `hhemp,const.in`
|psrc2bkr_parcel.py|Updates zones in primary parcel file: `inputs/accessibility/parcels_urbansim.txt`
|psrc2bkr_calibration.py|Updates zones in calibration summary input files (`scripts/summarize/inputs/calibration`): `survey.h5`, `TAZ_TAD_County.csv`, `FAZ_TAZ.xlsx`
|psrc2bkr_hhs.py|Updates household zone in synthetic population: `inputs/hh_and_person.h5`
|psrc2bkr_auto.py|Updatess origin and destination zones in truck model input: `inputs/4k/auto.h5`
|psrc2bkr_daysimtrips.py|Updates origin and destination zones in daysim seed trips: `inputs/daysim_outputs_seed_trips.h5`
|psrc2bkr_intrazonal.py|Updates from/to zones for intra-zonal inputs (inputs/IntraZonals): `origin_tt.in`, `destination_tt.in` 
|psrc2bkr_skims.py|Updates zones in seed skims: `inputs/[tod].h5`
|psrc2bkr_tazdistricts.py|Updates district correspondence in the TAZ index file: `inputs/TAZIndex.txt`
|psrc2bkr_trips.py|Updates zones in supplemental trips: `inputs/supplemental/trips/[tod].h5`
|psrc2bkr_trips_tod.py|Updates group name in time of day trip files: inputs/[tod].h5
|psrc2bkr_zonedata.py|Updates zones in supplemental model zone data: `inputs/supplemental/generation/landuse/tazdata.in`
|psrc2bkr_zonegroups.py|Updates puma zone groups and transit zones: `inputs/fares/transit_fare_zones.grt`, `inputs/supplemental/generation/ensembles/puma00.ens`
|daysiminputcheck.py|Checks consistency between daysim parcel file and network skims
|batchRepackH5.py|Repacks HDF5 files into smaller size
|run_bkr_sampling_tests.py|Runs sampling test runs|

##psrc2bkr_trucks.py
This script updates truck inputs located under `inputs/trucks`: `trucks.in`, `special_gen_light_trucks.in`, `special_gen_medium_trucks.in`, `medium_trucks_ei.in`, `medium_trucks_ie.in`, `medium_trucks_ee.in`, `heavy_trucks_ei.in`, `heavy_trucks_ie.in`, `heavy_trucks_ee.in`, `special_gen_heavy_trucks.in`, `agshar.in,minshar.in`, `prodshar.in`, `equipshar.in`, `tcushar.in`, `whlsshar.in`, `hhemp,const.in`.

The script contains following settings:

|Setting|Value|Description|
|----------|---------|------|
|wd|r"E:\Projects\Clients\bkr\model\soundcast\inputs\trucks"|
|runSpclGen| True|
|runExt| True|
|runTruck| True|
|runShares| True|
|runEmp| True|


##psrc2bkr_parcel.py
This script updates zones in primary parcel file: `inputs/accessibility/parcels_urbansim.txt`

## psrc2bkr_calibration.py
This script updates zones in calibration summary input files located under `scripts/summarize/inputs/calibration`: `survey.h5`, `TAZ_TAD_County.csv`, `FAZ_TAZ.xlsx`

## psrc2bkr_hhs.py
This script updates household zone in synthetic population: `inputs/hh_and_person.h5`

## psrc2bkr_auto.py
This script updates origin and destination zones in truck model input: `inputs/4k/auto.h5`

## psrc2bkr_daysimtrips.py
This script updates origin and destination zones in seed DaySim trips: `inputs/daysim_outputs_seed_trips.h5`

## psrc2bkr_intrazonal.py
This script updates from/to zones for intra-zonal inputs located under `inputs/IntraZonals`: `origin_tt.in`, `destination_tt.in`

## psrc2bkr_skims.py
This script updates zones in seed skims: `inputs/[tod].h5`

## psrc2bkr_tazdistricts.py
This script updates district correspondence in the TAZ index file: `inputs/TAZIndex.txt`

## psrc2bkr_trips.py
This script updates zones in supplemental trips: `inputs/supplemental/trips/[tod].h5`

## psrc2bkr_trips_tod.py
This script updates group name in time of day trip files: inputs/[tod].h5

## psrc2bkr_zonedata.py
This script updates zones in supplemental model zone data: `inputs/supplemental/generation/landuse/tazdata.in`

## psrc2bkr_zonegroups.py
This script updates puma zone groups and transit zones: `inputs/fares/transit_fare_zones.grt`, `inputs/supplemental/generation/ensembles/puma00.ens`

## daysiminputcheck.py
This script checks consistency between daysim parcel file and network skims

## batchRepackH5.py
This script repacks HDF5 files into smaller size

## run_bkr_sampling_tests.py
This script runs sampling test runs