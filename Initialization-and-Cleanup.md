# Initialization
When BKRCast starts to run, it will copy many input files from its scenario input folders to model input folders where BKRCast code is able to load scenario specific input files.  


Source | Destination | Type
-------|-------------|-----
`base_inputs/networks` | `inputs/networks` | directory
`base_inputs/observed` | `inputs/observed` | directory
`base_inputs/extra_attributes` | `inputs/extra_attributes` | directory
`base_inputs/tolls` | `inputs/tolls` | directory
`base_inputs/vdfs` | `inputs/vdfs | directory
`base_inputs/IntraZonals` | inputs/IntraZonals` | directory
`base_inputs/Fares` | `inputs/Fares` | directory
`base_inputs/trucks` | `inputs/trucks`  | directory
`base_inputs/accessibility` | `inputs/accessibility` | directory
`base_inputs/landuse/distribute_jblm_jobs.csv` | `inputs/accessibility` | file
`base_inputs/landuse/parcels_military.csv` | `inputs/accessibility` | file
`base_inputs/bikes` | `inputs/bikes` | directory
`base_inputs/supplemental` | `inputs/supplemental` | directory
`base_inputs/supplemental/trips` | `outputs/supplemental` | directory
`base_inputs/4k` | `inputs/4k` | directory
`base_inputs/popsim/hh_and_persons.h5` | `inputs/` | file
`base_inputs/landuse/parking_gz.csv` | `inputs/` | file
`base_inputs/landuse/lu_type.csv` | `inputs/` | file
`main_input_folder/etc/survey.h5` | `scripts/summarize/inputs/calibration` | file
`base_inputs/pnr/p_r_nodes.csv` | `inputs/` | file  
# Cleanup