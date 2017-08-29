The following three files (in the master directory) contain primary settings for the BKRCast model:
* [input_configuration.py](input_configuration)
  * Model run settings such as data directory, what components to run, and number of iterations, among others 
* [emme_configuration.py](emme_configuration)
  * Settings for Emme procedures such as inputs, outputs, time periods, and zones, among others
* [daysim_configuration_template.properties](daysim_configuration)
  * Template DaySim settings file.  The $TOKENS in this file are updated based on values in input_configuration.py.  The rest of the settings typically do not need to be changed.

