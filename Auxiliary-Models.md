Auxiliary models includes the following sections:  
    * [Supplemental](https://github.com/bellevuewa/BKRCast/wiki/Auxiliary-Models#supplemental)  
    * [Trucks](https://github.com/bellevuewa/BKRCast/wiki/Auxiliary-Models#trucks)  
    * [Update to Future Year](https://github.com/bellevuewa/BKRCast/wiki/Auxiliary-Models#update_to_Future_Year)  

# Supplemental
Supplemental models include external trips, group quarters and special generators. These trips are modeled in traditional 4-step trip model. External trips include internal-external, external-internal, and external-external trips. The first two types of external trip ends are estimated by trip generation model [`generation.py`](https://github.com/bellevuewa/BKRCast/blob/master/scripts/supplemental/generation.py). The trip ends of externals-externals, internal-external, external-internal, group quarters and special generators are then balanced by [`generation.py`](https://github.com/bellevuewa/BKRCast/blob/master/scripts/supplemental/generation.py), and distributed by [`distribution.py`](https://github.com/bellevuewa/BKRCast/blob/master/scripts/supplemental/distribution.py). OD matrices for supplemental passenger trips are then created.  

More details can be found from [PSRC 4K model documentation](https://www.psrc.org/sites/default/files/4kmodeldocumentation4.0.3.pdf).  

Below is a list of files residing in `inputs\supplemental` folder.   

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

Below is a list of files residing in `inputs\supplemental\generation` folder.  

|Name|Type|Description|
|:----|:----|:-----------|
[external.csv](https://github.com/bellevuewa/BKRCast/wiki/Auxiliary-Models/#externalscsv) | File | Productions and attractions for externals, being used in supplemental module (in new base year)
[externals-2014.csv](https://github.com/bellevuewa/BKRCast/wiki/Auxiliary-Models/#externalscsv) | File | backup of externals.csv used in 2014 base year model
pumshhxc_income-collegestudents.xlsx | File | PUMS household crossclassification data for college students
ensembles | Directory | 
landuse | Directory | land use for trip model (for EI/IE/EE)
pums | Directory | PUMS household cross classification
rates | Directory | trips rates for EI/IE/EE
specialgenerators | Directory | Not used

Below is a list of files residing in `inputs\supplemental\generation\ensembles` folder.  

|Name|Type|Description|
|:----|:----|:-----------|
puma00.ens| |

Below is a list of files residing in `inputs\supplemental\generation\landuse` folder.  

|Name|Type|Description|
|:----|:----|:-----------|
[tazdata.in](https://github.com/bellevuewa/BKRCast/wiki/Auxiliary-Models/#tazdatain) | File | PSRC 4K model land use, being used in supplemental module.
[tazdata_2014.in](https://github.com/bellevuewa/BKRCast/wiki/Auxiliary-Models/#tazdatain) | File | 2014 PSRC 4K model land use, backup only
tazdata_2014.csv | File | 2014 4K model land use in csv in spreadsheet format

Below is a list of files residing in `inputs\supplemental\generation\pums` folder.  

|Name|Type|Description|
|:----|:----|:-----------|
pumshhxc_income-collegestudents.in | File | 
pumshhxc_income-k12students.in | File | 
pumshhxc_income-size-workers.in | File | 
pumshhxc_income-size-workers-vehicles.in | File | 

Below is a list of files residing in `inputs\supplemental\generation\rates` folder.  

|Name|Type|Description|
|:----|:----|:-----------|
hh_triprates.in | File | 
nonhh_triprates.in | File | 


The seed supplemental trips are used when `run_skims_and_paths_seed_trips` is set to `True` in input_configuration.py. In that case, BKRCast used DaySim seed trips and seed supplemental trips to assign an initial demand on the network and create an initial set of skims. The seed supplemental trips can be updated from a previous model run outputs.

While transferring PSRC's SoundCast model to BKRCast, the seed supplemental trips were converted from PSRC's 4k zone system to BKR's zone system using [`psrc2bkr_trips.py`](https://github.com/RSGInc/BKRCast/wiki/SoundCast-to-BKRCast#psrc2bkr_tripspy) under `psrc_to_bkrcast_scripts`. The conversion is no longer required as the supplemental trips from a previous BKRCast run (`outputs/supplemental/[tod].h5`) can be used as seed supplemental trips for any new BKRCast run.  

**Supplemental trips are generated only once and it does not change through feedback loop.**

## Generation ([`generation.py`](https://github.com/bellevuewa/BKRCast/blob/master/scripts/supplemental/generation.py))
Production and attraction trip ends by purpose (all region) are calculated by multiplying the cross-classification table (tazdata.in) and trip rate tables (`hh_triprates.in` and `nonhh_triprates.in`). The following purposes are modeled:  
 * Home-based work (hbw)
 * Home-based college (col)
 * Home-based school (sch)
 * Home-based shop (hsp)
 * Home-based other (hbo)
 * Non-home-based work (wko)
 * Non-home-based other (oto)

Group quarters include college dormitories, military, and others(retired homes).  
The outcome from the cross classification model is a production/attraction (PA) table, with 24 columns representing productions and attractions, and 1359 rows representing each individual TAZ. Special generators are then added to this PA table. The table is balanced to production (except col which is balanced to attraction). Some placeholders, like park_and_ride and dummy zones, are then added to make it complete TAZ system. The final products from `generation.py` are exported to `prod_att.csv` and `gp_prod_att.csv` in `outputs` folder.

### tazdata.in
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

### External Stations
External stations are defined the same as in Soundcast. Below is the external locations. The handwritten numbers are BKR TAZ numbers used for external stations. The same table can be found in page 35 of [PSRC 4K model documentation](https://www.psrc.org/sites/default/files/4kmodeldocumentation4.0.3.pdf).  
![External_Stations](images/External_stations.PNG)


Future projection can be reached by using these annual growth factors.

### externals.csv

Column  | Description | Values
--------|-------------|-------
taz     |BKRCast TAZ where external stations are located | 
hbwpro  | HBW production | 
colpro  | Home based collection production | 
hsppro  | Home based shopping production  | 
hbopro  | Home based others production  |
schopro | Home based school production |
wkopro  | Work based others production |
otopro  | Other based others production |
empty1  | |
hbwatt  | Home based work attraction | 
colatt  | Home based college attraction | 
hspatt  | Home based shopping attraction | 
hboatt  | Home based others attraction | 
schatt  | Home based school attraction | 
wkoatt  | Work based others attraction | 
otoatt  | Other based others attraction | 
empty2  | |
hw1pro  | |
hw2pro  | |
hw3pro  | |
hw4pro  | |
hw1att  | |
hw2att  | |
hw3att  | |
hw4att  | |



### Special Generators
No special generators are defined inside BKR area. Three HBO special generators and one airport special generator are defined in externals. The same table can be found in page 34 of [PSRC 4K model documentation](https://www.psrc.org/sites/default/files/4kmodeldocumentation4.0.3.pdf).  
![special generators](images/Special_generator.PNG)   
The special generators are hard coded in [`emme_configuration.py`](https://github.com/bellevuewa/BKRCast/blob/master/emme_configuration.py).  
  
Airport special generator annual growth rate is from the Port of Seattle. HBO special generators (Seattle Center, Exhibition Center, and Tacoma Dome) assume the same growth rate as [auto externals](https://github.com/bellevuewa/BKRCast/wiki/Auxiliary-Models/_edit#external-stations). Truck special generators assume the same growth rate as employment growth which is the same as truck externals.  

Airport special generator annual growth rate:  
2014 - 2020: 3.65%  
2020 - 2030: 2.69%  
2030 - 2040: 2.18%  

Airport trips are assumed 75% home based and 25% work based.  

## Distribution ([`distribution.py`](https://github.com/bellevuewa/BKRCast/blob/master/scripts/supplemental/distribution.py)
Cost and distance between an OD pair are calculated by averaging AM and PM skims. Friction factors are then calculated based on the skims, friction coefficients, auto operating cost and value of time. 

|Name|Description|
|----|-----------|
Fiction coefficients| `gravity_model.json`
[autoop (auto operating cost)](https://github.com/bellevuewa/BKRCast/blob/7bdbf7b5ecc4d33bf8c592d1b74ad6ad8e29b6b0/emme_configuration.py#L203) | 16.75
[avotda (VOT)](https://github.com/bellevuewa/BKRCast/blob/7bdbf7b5ecc4d33bf8c592d1b74ad6ad8e29b6b0/emme_configuration.py#L204) | 0.0303
 
After distribution, only external and special generator trips (daily trips) are retained and further split by mode and time of day. The final trip tables are exported to h5 files in `outputs\supplemental` folder.  

# Trucks
Truck model is also implemented in traditional four step model format. This `inputs\trucks` folder contains input data and settings for the truck model. It is borrowed from PSRC's 4K model and modified to fit BKRCast condition. For details about this truck model, read [PSRC 4K model documentation](https://www.psrc.org/sites/default/files/4kmodeldocumentation4.0.3.pdf).  

|Name|Description|
|----|-----------|
|[`tazdata.in`](https://github.com/bellevuewa/BKRCast/wiki/Auxiliary-Models#tazdatain)|Zone land-use variables; households by income, employment, group quarter population, college (full-time) enrollment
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


AM auto network is also used as truck model network. [`truck_model.py`](https://github.com/bellevuewa/BKRCast/blob/master/scripts/trucks/truck_model.py) is called to generate truck trips, distribute trips to appropriate TAZs, and create OD matrices in four time periods. Three truck classes are modeled: light truck, medium truck and heavy truck.  

The socioeconomic data (`tazdata.in`, cross classification table) in the truck model is consistent with the auto model, except that the employment data are further stratified into more categories for more accurate estimate truck travel. The employment categories used in the truck model are as follows.  
* Agriculture/Forestry/Fishing  
* Mining
* Construction
* Manufacturing (products and equipment)
* Transportation/Communication/utilities
* Wholesale
* Retail
* FIRES
* Education and government 

These extra employment data are further split from factors stored in `whlsshar.in`, `prodshar.in`, `tcushar.in`, `minshar.in`, `agshar.in`, `const.in`, and `equipshar.in`.  

Final truck matrices are exported to `auto.h5` in `inputs/4k` folder. 


# Update to a Future Year
## Supplemental Trips
When creating a future year model, we should also update supplemental trips. Follow the following steps.   
1. Update `tazdata.in` file and `externals.csv` file.  Use the utility tool [`update_externals.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/supplemental/update_externals.py).  
Use the following annual growth rate for external stations (`external.csv`).   
2014 - 2025: 1.14%  
2025 - 2040: 0.77%  
1. Change [`HORIZON_YEAR`](https://github.com/bellevuewa/BKRCast/blob/7bdbf7b5ecc4d33bf8c592d1b74ad6ad8e29b6b0/emme_configuration.py#L3) variable to appropriate year.  
All special generators in auto model will be automatically updated based on the following growth rates.  
**Airport special generator** annual growth rate:  
2014 - 2020: 3.65%  
2020 - 2030: 2.69%  
2030 - 2040: 2.18%  
**Truck special generator** annual growth rate:  
2014 - 2025: 1.37%  
2025 - 2040: 1.48%  
1. Group quarters are not updated at this time. We will update it when data becomes available.  

## Trucks
Follow the following steps to update the truck model.  
1. Overwrite `tazdata.in` in truck folder with updated one from supplemental trip module. 
2. Update truck externals with the following annual growth rates. 
Truck annual growth rate:  
2014 - 2025: 1.37%  
2025 - 2040: 1.48%  
These are external files:  

File|
----|
medium_truck_ei.in
medium_truck_ie.in
medium_truck_ee.in
heavy_truck_ei.in
heavy_truck_ie.in
heavy_truck_ee.in

3. Update truck special generators using the following annual growth rates. These rates are the same as truck externals.  
Truck annual growth rate:  
2014 - 2025: 1.37%  
2025 - 2040: 1.48%  
These are truck special generators:  

File|
----|
special_gen_light_trucks.in
special_gen_medium_trucks.in
special_gen_heavy_trucks.in

4. Other input files may be updated, subject to data availability.  
These files are employment split factor files, truck time of day factors, gravity model coefficients, and truck operating cost