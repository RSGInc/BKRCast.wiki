This section contains four sub-sections:
- [System Setup](https://github.com/RSGInc/BKRCast/wiki/BKRCast%20Setup#system-setup)
- [Model Setup](https://github.com/RSGInc/BKRCast/wiki/BKRCast%20Setup#model-setup)
- [Model Directory](https://github.com/RSGInc/BKRCast/wiki/BKRCast%20Setup#model-directory)
- [Run Settings](https://github.com/RSGInc/BKRCast/wiki/BKRCast%20Setup#model-run-settings)

## System Setup

To prepare a machine for a BKRCast run, follow the following steps:

### Anaconda Installation
* Anaconda can be downloaded from https://www.continuum.io/downloads. Choose 64bit version with Python 2.7.
* Open Anaconda prompt window, install Pandana by `pip install pandana`.
* Open Windows Environment variables setting, find system variable Path. Click Edit button. Move all Anaconda related paths (most like at the very end) to the very beginning. Save your change.

### Anaconda Python
* Find your python install folder in windows file explorer and delete the folder ‘ply’ under `Ananconda2\Lib\site-packages`.
* Copy the file `[Emme Path]\Python27\Lib\site-packages\Inro.pth` to Anaconda python install : `Anaconda2\Lib\site-packages`

Emme's Python libraries can conflict with the Anaconda install used to run Python. As of Emme release 4.2.3, there is a known conflict with the Anaconda libraries. The "ply" library from Anaconda clashes with Emme. INRO's solution is to remove this library from the Anaconda install and rely on the Emme version instead. This can be done from the command prompt with `conda uninstall ply`. When this library is removed from Anaconda, Emme will look to its local install of these packages, which should have no conflicts.

### EMME
* Open EMME Desktop
* Go to Tools --> Application Options --> Modeller.

![Setup EMME](images/setup_emme.png)

* Change ‘Python path’ to point to your Anaconda install folder and click “OK”.
* Close EMME

### GitHub Installation
* Download and install Github desktop from https://desktop.github.com/. 
* Download and install git-lfs from https://git-lfs.github.com/. 
* Start Git LFS by entering `git lfs install` on a command line window.

![Start Git LFS](images/start_git_lfs.png)

## Model Setup
Follow the steps below to setup BKRCast on your machine:

1. Download setup

  * Clone the [BKRCast repository] (https://github.com/rsginc/bkrcast). This is a public repository and primarily contains scripts/programs and configuration files. `git clone https://github.com/RSGInc/BKRCast`
  * Clone the [BKRCast inputs repository] (https://github.com/RSGInc/BKRCastInputs). Due to large file sizes this repository will take some time to download all the files to your machine. This is a private repository and as name suggests contains input files. `git clone https://github.com/RSGInc/BKRCastInputs`

1. Copy `.h5` files under `inputs\supplemental\trips` to `outputs\supplemental`
1. Update [input_configuration.py](https://github.com/RSGInc/BKRCast/blob/master/input_configuration.py) and [input_configuration_simple.py](https://github.com/RSGInc/BKRCast/blob/master/input_configuration_simple.py):

  * Set ‘project_folder’ to the BKRCast folder on your machine

  ![Update input_configuration.py](images/update_input_config.png)

  ![Update input_configuration_simple.py](images/update_input_config_simple.png)

## Model Directory
The working model directory contains following directories/files:

|Name|Type|Description |
|----|----|------------|
|inputs|Directory|Model inputs|
|daysim_2016|Directory|Daysim executable and supporting files|
|scripts|Directory|Python scripts|
|outputs|Directory|Model outputs|
|run_bkrcast.py|File|Main model run file|
|emme_configuration.py|File|Emme configuration settings file|
|input_configuration.py|File|Model configuration settings file|
|input_configuration_simple.py|File|Model configuration settings file - simple version|
|daysim_configuration_template.properties|File|daysim configuration settings template file|
|psrc_to_bkrcast_scripts|Directory| Python scripts used to convert psrc inputs to bkrcast|

## Model Run Settings
Several model run settings are available in [input_configuration.py](https://github.com/RSGInc/BKRCast/blob/master/input_configuration.py) and can be changed as desired.

For example:
* **DaySim household sampling rate:** the rate can be updated using ‘pop_sample’. Where a sampling rate is represented as 1 in X (10 means 1/10 = 0.10). Sampling rates are provided for three feedback iterations.
* **Synthetic population sampling by district:** the sampling method can be changed using ‘sampling option’. Five sampling options are available to choose from and are provided in ‘pop_sample_district’ (each option is a column).
* **Number of assignment iterations:** the assignment iterations are provided through ‘max_iteration_list’. The setting contains values for each of the three feedback iterations.

![Settings in input_configuration.py](images/settings_input_config.png)

A full list of the settings is available [here](Input Configuration Settings).

In addition, inputs, outputs, and parameters settings can also be updated using the following configuration files:
* [emme_configuration.py](emme_configuration) - settings for EMME calculations
* [bike_configuration.py](bike_configuration) - settings for bike model
* [truck_configuration.py](truck_configuration) - settings for truck model
* [accessibility_configuration.py](accessibility_configuration) - settings for accessibility calculations
* [daysim_configuration_template.properties](daysim_configuration) - DaySim settings