The following three files (in the master directory) contain primary settings for the BKRCast model:
* [input_configuration.py](input_configuration)
  * Model run settings such as data directory, what components to run, and number of iterations, among others 
* [emme_configuration.py](emme_configuration)
  * Settings for Emme procedures such as inputs, outputs, time periods, and zones, among others
* [daysim_configuration_template.properties](daysim_configuration)
  * Template DaySim settings file.  The $TOKENS in this file are updated based on values in input_configuration.py.  The rest of the settings typically remain unchanged.

## Model Folder Structure Reset
As an option, the model folder can be reset to minimum size by running the script [`reset_model_structure.py`](https://github.com/bellevuewa/BKRCast/blob/master/reset_model_structure.py).  

The following folders will be removed by this script.  
* `inputs/4k`
* `inputs/supplemental`
* `outputs`
* `inputs/bikes`
* `inputs/accessibility`
* `inputs/trucks`
* `inputs/Fares`
* `inputs/IntraZonals`
* `inputs/vdfs`
* `inputs/tolls`
* `inputs/extra_attributes`
* `inputs/observed`
* `inputs/networks`
* `projects`
* `banks`
* `daysim`
* `working`

The following files will be removed by the script.  
* `inputs/parking_gz.csv`
* `inputs/lu_type.csv`
* `inputs/p_r_nodes.csv`
* `households_persons_file`
* `inputs/6to9.h5`
* `inputs/9to1530.h5`
* `inputs/1530to1830.h5`
* `inputs/1830to6.h5`

