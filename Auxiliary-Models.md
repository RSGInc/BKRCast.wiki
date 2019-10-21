# Supplemental
This directory contains inputs used in supplemental models (E-I/I-E/E-E, external station, group quarters and special generators). These trips are modeled in traditional 4-step trip model. [`generation.py`](https://github.com/bellevuewa/BKRCast/blob/master/scripts/supplemental/generation.py) is called to generate supplemental trips and [`distribution.py`](https://github.com/bellevuewa/BKRCast/blob/master/scripts/supplemental/distribution.py) to distribute supplemental trips.

|Name|Type|Description|
|:----|:----|:-----------|
|generation|Directory|Inputs for supplemental trip generation
|trips|Directory|Seed supplemental trips.  These h5 files are copied to outputs/supplemental folder but then all files under this folder are deleted right before supplemental trip generation starts. The supplemental trip tables are actually generated from scratch. So these h5 files are not in use by BKRCast.
|gravity_model.json|File|Gravity model coefficients by purpose, used in calculations of friction factors
|inc_college_dict.json|File|
|inc_k12_dict.json|File|
|inc_size_workers_dict.json|File|
|inc_veh_dict.json|File|
|matrix_balancing_spec.json|File|
|mode_dict.json|File|
|purp_tod_dict.json|File|
|time_dict.json|File|

The seed supplemental trips are used when `run_skims_and_paths_seed_trips` is set to `True` in input_configuration.py. In that case, BKRCast used DaySim seed trips and seed supplemental trips to assign an initial demand on the network and create an initial set of skims. The seed supplemental trips can be updated from a previous model run outputs.

While transferring PSRC's SoundCast model to BKRCast, the seed supplemental trips were converted from PSRC's 4k zone system to BKR's zone system using [this script](https://github.com/RSGInc/BKRCast/wiki/SoundCast-to-BKRCast#psrc2bkr_tripspy) under `psrc_to_bkrcast_scripts`. The conversion is no longer required as the supplemental trips from a previous BKRCast run (`outputs/supplemental/[tod].h5`) can be used as seed supplemental trips for any new BKRCast run.  

**Supplemental trips are generated only once and it does not change through feedback loop.**

# E-E/E-I/I-E Trips


## tazdata.in
Column|Name|Description|
---|---|---|
101|PCTMF|Pct MF - Not used|
102|HH1|HH - income1|
103|HH2|HH - income2|
104|HH3|HH - income3|
105|HH4|HH - income4|
106|GQI|Not used|
107|GQN|Not used|
108|POP|Population - Not used|
109|RET1|Retail Employment|
110|RET2|Not used|
111|RET3|Not used|
112|FIRES1|FIRES Employment|
113|FIRES2|Not used|
114|FIRES3|Not used|
115|GOV1|Government Employment|
116|GOV2|Not used|
117|GOV3|Not used|
118|EDU|Education Employment|
119|WTCU|Not used|
120|MANU|Manufacturing + WTCU Employment|
121|FTEUNIV|College FTE|
122|GQDORM|Group Quarters - College Dorms|
123|GQMILH|Group Quarters - Military Housing|
124|GQOTH|Group Quarters - Other|

# External Stations
External stations are defined the same as in Soundcast. Below is the external locations. The handwritten numbers are BKR TAZ numbers used for external stations. The same table can be found in page 35 of [PSRC 4K model documentation](https://www.psrc.org/sites/default/files/4kmodeldocumentation4.0.3.pdf).  
![External_Stations](images/External_stations.PNG)

Auto external annual growth rates which is the same as population growth are given as follows:  
2014 - 2025: 1.14%  
2025 - 2040: 0.77%  

Future projection can be reached by using these annual growth factors.

# Trucks
This directory contains data and settings for the truck model.

|Name|Description|
|----|-----------|
|tazdata.in|Zone land-use variables; households by income, employment, group quarter population, college (full-time) enrollment
|hhemp|Household and employment data by zone
|trucks.in|Zones with industrial use allowed
|district19_ga.ens|Zone partions: ga01(Bellevue), ga02(Kirkland), ga03(Redmond), ga04(Bellevue Fringe), ga05(Kirkland Fringe), ga06(Redmond Fringe), ga07(External), ga08(External Stations), ga09(Park and Ride)
|agshar.in|Agricultural/forestry/fishing employment share in TAZ
|equipshar.in|Manufacturing (equipment) employment share in TAZ
|minshar.in|Mining share in TAZ
|prodshar.in|Manufacturing (products) employment share in TAZ
|tcushar.in|Transportation/communication/utilities employment share in TAZ
|whlsshar.in|Wholesale employment share in TAZ
|const.in|Construction employment in TAZ
|medium_trucks_ee.in|External-external medium truck trips (2014)
|medium_trucks_ei.in|External-internal medium truck trips (2014)
|medium_trucks_ie.in|Internal-external medium truck trips (2014)
|heavy_trucks_ee.in|External-external heavy truck trips (2014)
|heavy_trucks_ei.in|External-internal heavy truck trips (2014)
|heavy_trucks_ie.in|Internal-external heavy truck trips (2014)
|heavy_trucks_reeb_ee.in|needed?
|heavy_trucks_reeb_ei.in|needed?
|heavy_trucks_reeb_ie.in|needed?
|special_gen_light_trucks.in|Light-truck trips to special generators
|special_gen_medium_trucks.in|Medium-truck trips to special generators
|special_gen_heavy_trucks.in|Heavy-truck trips to special generators
|truck_operating_costs.in|Truck operating cost (cents per mile) by truck type
|matrix_balancing_spec.txt|Matrix balancing specifications for Emme module
|matrix_calc_spec.txt|Matrix calculation specifications for Emme module
|origin_emp_dict.txt|
|parcels_allowable_lu.txt|
|truck_emp_dict.txt|
|truck_gen_calc_dict.txt|
|truck_matrices_dict.txt|
|truck_tod_factor_dict.txt|
|input_skims.txt|


# Special Generators
No special generators are defined inside BKR area. Three HBO special generators and one airport special generator are defined in externals. The same table can be found in page 34 of [PSRC 4K model documentation](https://www.psrc.org/sites/default/files/4kmodeldocumentation4.0.3.pdf).  
![special generators](images/Special_generator.PNG)   
The special generators are hard coded in [`emme_configuration.py`](https://github.com/bellevuewa/BKRCast/blob/master/emme_configuration.py).  
  
Airport special generator annual growth rate is from the Port of Seattle. HBO special generators (Seattle Center, Exhibition Center, and Tacoma Dome) assume the same growth rate as [auto externals](https://github.com/bellevuewa/BKRCast/wiki/Auxiliary-Models/_edit#external-stations). Truck special generators assume the same growth rate as employment growth which is the same as truck externals.  

Airport special generator annual growth rate:  
2014 - 2020: 3.65%  
2020 - 2030: 2.69%  
2030 - 2040: 2.18%  

Truck special generator annual growth rate:  
2014 - 2025: 1.37%  
2025 - 2040: 1.48%  

# Bikes
This directory contains inputs for bike model.

|Name|Description|
|----|-----------|
|bike_counts.csv|Bike counts in roadway network in format: inode, jnode, bike facility class, count
|emme_attr.in|Bike attributes in roadway network in format: inode, jnode, bike facility class, slope
|bkwt.in|Intermediate output with bike weights for roadway links in format: inode, jnode, bike weight

# 4k
This directory contains truck model inputs based on estimates from the trip-based 4k model.

|File Name|Description|
|----|------|
|auto.h5|Trips by four time periods|

# etc
This directory contains other inputs, such as seed trips for DaySim and survey files for DaySim outputs validation.

|File Name|Description|
|----|------|
|daysim_output_seed_trips.h5|Seed trips to use in first iteration of DaySim|
|survey.h5|Household travel survey for DaySim estimation validation summaries|
