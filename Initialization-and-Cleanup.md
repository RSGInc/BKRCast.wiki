# Initialization
When BKRCast starts to run, it will copy many input files from its scenario input folders to model input folders where BKRCast code is able to load scenario specific input files.  


Source | Destination | Type | Module
-------|-------------|------|-------
`base_inputs/networks` | `inputs/networks` | directory | 
`base_inputs/observed` | `inputs/observed` | directory
`base_inputs/extra_attributes` | `inputs/extra_attributes` | directory
`base_inputs/tolls` | `inputs/tolls` | directory
`base_inputs/vdfs` | `inputs/vdfs` | directory
`base_inputs/IntraZonals` | `inputs/IntraZonals` | directory
`base_inputs/Fares` | `inputs/Fares` | directory
`base_inputs/trucks` | `inputs/trucks`  | directory
`base_inputs/accessibility` | `inputs/accessibility` | directory
`base_inputs/landuse/distribute_jblm_jobs.csv` | `inputs/accessibility` | file
`base_inputs/landuse/parcels_military.csv` | `inputs/accessibility` | file
`base_inputs/bikes` | `inputs/bikes` | directory
`base_inputs/supplemental` | `inputs/supplemental` | directory
`base_inputs/4k` | `inputs/4k` | directory
`base_inputs/popsim/hh_and_persons.h5` | `inputs/` | file
`base_inputs/landuse/parking_gz.csv` | `inputs/` | file
`base_inputs/landuse/lu_type.csv` | `inputs/` | file
`main_input_folder/etc/survey.h5` | `scripts/summarize/inputs/calibration` | file
`base_inputs/pnr/p_r_nodes.csv` | `inputs/` | file
`parcels_file_folder/parcels_urbansim.txt` | `inputs/accessibility` | file | accessibility calculation
`base_inputs/landuse/parcels_military.csv` | `inputs/accessibility` | file | accessibility calculation
`base_inputs/landuse/distribute_jblm_jobs.csv` | `inputs/accessibility` | file | accessibility calculation
`base_inputs/landuse/parking_gz.csv` | `inputs/` | file | accessibility calculation
`base_inputs/accessibility/all_streets_links_2014.csv` | `inputs/accessibility` | file | accessibility calculation
`base_inputs/accessibility/all_streets_nodes_2014.csv` | `inputs/accessibility` | file | accessibility calculation
`base_inputs/landuse/hourly_parking_costs.csv` | `inputs/accessibility` | file | accessibility calculation
`base_inputs/landuse/daily_parking_costs.csv` | `inputs/accessibility` | file | accessibility calculation
`base_inputs/supplemental/trips` | `outputs/supplemental` | directory | if `run_copy_seed_supplemental_trips == True`
`base_inputs/seed_skims` | `inputs/` | directory | if `run_skims_and_paths_seed_trips == False and run_copy_seed_skims == True`
`inputs/etc/worksheets` | `projects/tod/Worksheets` | directory | create EMME projects
`inputs/etc/Media` | `projects/tod/Media` | directory | create EMME projects
`base_inputs/shadow_pricing/shadow_prices.txt` | `working` | file | if `should_build_shadow_price == False`

# Cleanup
After the model run, these files are automatically removed. 

Files 
----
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




