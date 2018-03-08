The master model directory should contain the following directories/files after a BKRCast model run:

|Name|Type|Source|Description |
|----|----|------------|----|
|[inputs](https://github.com/RSGInc/BKRCast/wiki/Inputs)|Directory|Initial Setup|Model inputs|
|daysim_2016|Directory|Initial Setup|DaySim executable and supporting files. This directory contains the master copy of Daysim files. During the model setup, the executables in this directory are copied to daysim folder where the daysim executable is running.|
|[scripts](https://github.com/RSGInc/BKRCast/wiki/Scripts)|Directory|Initial Setup|Python scripts|
|daysim|Directory|Model Run|DaySim executable and supporting files. This is the working copy of Daysim.|
|projects|Directory|Model Run|Emme projects
|Banks|Directory|Model Run|Emme banks
|working|Directory|Model Run|DaySim working directory
|[outputs](https://github.com/RSGInc/BKRCast/wiki/Outputs)|Directory|Model Run|Model outputs|
|run_bkrcast.py|File|Initial Setup|Main model run file|
|[emme_configuration.py](https://github.com/RSGInc/BKRCast/wiki/emme_configuration)|File|Initial Setup|Emme configuration settings file|
|[input_configuration.py](https://github.com/RSGInc/BKRCast/wiki/Input%20Configuration%20Settings)|File|Initial Setup|Model configuration settings file|
|input_configuration_ simple.py|File|Initial Setup|Model configuration settings file (simple version)|
|[daysim_configuration_ template.properties](https://github.com/RSGInc/BKRCast/wiki/daysim_configuration)|File|Initial Setup|DaySim configuration settings template file|
|[psrc_to_bkrcast_scripts](https://github.com/RSGInc/BKRCast/wiki/SoundCast-to-BKRCast)|Directory|Initial Setup| Python scripts used to convert PSRC model inputs to BKRCast model inputs|