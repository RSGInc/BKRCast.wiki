# Initialization
When BKRCast starts to run, it will copy many input files from its scenario input folders to model input folders where BKRCast code is able to load scenario specific input files.  


Source | Destination | Type | Module
-------|-------------|------|-------
[`base_inputs/networks`](Inputs#networks) | `inputs/networks` | directory | 
[`base_inputs/observed`](Inputs#observed) | `inputs/observed` | directory
[`base_inputs/extra_attributes`](Inputs#extra_attributes) | `inputs/extra_attributes` | directory
[`base_inputs/tolls`](Inputs#tolls) | `inputs/tolls` | directory
[`base_inputs/vdfs`](Inputs#vdfs) | `inputs/vdfs` | directory
[`base_inputs/IntraZonals`](Inputs#IntraZonals) | `inputs/IntraZonals` | directory
[`base_inputs/Fares`](Inputs#Fares) | `inputs/Fares` | directory
[`base_inputs/trucks`](Inputs#trucks) | `inputs/trucks`  | directory
[`base_inputs/accessibility`](Inputs#accessibility) | `inputs/accessibility` | directory
[`base_inputs/bikes`](Inputs#bikes) | `inputs/bikes` | directory
[`base_inputs/supplemental`](Inputs#supplemental) | `inputs/supplemental` | directory
[`base_inputs/4k`](Inputs#4k) | `inputs/4k` | directory
[`base_inputs/popsim/hh_and_persons.h5`](File-Format#synthetic-population-hh_and_personsh5) | `inputs/` | file
[`base_inputs/landuse/lu_type.csv`](File-Format#lu_typecsv) | `inputs/` | file
`main_input_folder/etc/survey.h5` | `scripts/summarize/inputs/calibration` | file
[`base_inputs/pnr/p_r_nodes.csv`](File-Format#p_r_nodescsv) | `inputs/` | file
[`parcels_file_folder/parcels_urbansim.txt`](Inputs#parcels_urbansimtxt) | `inputs/accessibility` | file | accessibility calculation
[`base_inputs/accessibility`](Inputs#accessibility) | `inputs/accessibility` | file | accessibility calculation
[`base_inputs/landuse/distribute_jblm_jobs.csv`](File-Format#distribute_jblm_jobscsv) | `inputs/accessibility` | file | accessibility calculation
[`base_inputs/landuse/parking_gz.csv`](File-Format#parking_gzcsv) | `inputs/` | file | accessibility calculation
[`base_inputs/accessibility/all_streets_links_2014.csv`](File-Format#all_streets_links_2014csv) | `inputs/accessibility` | file | accessibility calculation
[`base_inputs/accessibility/all_streets_nodes_2014.csv`](File-Format#all_streets_nodes_2014csv) | `inputs/accessibility` | file | accessibility calculation
[`base_inputs/landuse/hourly_parking_costs.csv`](File-Format#hourly_parking_costscsv) | `inputs/accessibility` | file | accessibility calculation
[`base_inputs/landuse/daily_parking_costs.csv`](File-Format#daily_parking_costscsv) | `inputs/accessibility` | file | accessibility calculation
`base_inputs/supplemental/trips` | `outputs/supplemental` | directory | if `run_copy_seed_supplemental_trips == True`
`base_inputs/seed_skims` | `inputs/` | directory | if `run_skims_and_paths_seed_trips == False and run_copy_seed_skims == True`
`inputs/etc/worksheets` | `projects/tod/Worksheets` | directory | create EMME projects
`inputs/etc/Media` | `projects/tod/Media` | directory | create EMME projects
`base_inputs/shadow_pricing/shadow_prices.txt` | `working` | file | if `should_build_shadow_price == False`

# Cleanup
After the model run, these files are automatically removed. 

Files|
----|
`working/household.bin`
`working/household.pk`
`working/parcel.bin`
`working/parcel.pk`
`working/parcel_node.bin`
`working/parcel_node.pk`
`working/park_and_ride.bin`
`working/park_and_ride_node.pk`
`working/person.bin`
`working/person.pk`
`working/zone.bin`
`working/zone.pk`
`inputs/accessibility/parcels_urbansim.txt`
`inputs/accessibility/buffered_parcels.dat`
`inputs/accessibility/buffered_parcels.csv`




