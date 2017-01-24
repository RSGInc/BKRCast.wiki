## System Setup

To prepare a machine for a BKRCast run, follow the following steps:

### Anaconda Python
* Find your python install folder in windows file explorer and delete the folder ‘ply’ under `Ananconda2\Lib\site-packages`.

### EMME
* Open EMME Desktop
* Go to Tools --> Application Options --> Modeller.

![Setup EMME](images/setup_emme.png)

* Change ‘Python path’ to point to your Anaconda install folder and click “OK”.
* Close EMME

### GitHub
* Start Git LFS by entering `git lfs install` on a command line window.

![Start Git LFS](images/start_git_lfs.png)

## Model Setup
Follow the steps below to setup BKRCast on your machine:

1. Download setup

  * Clone the [BKRCast setup repository] (https://github.com/rsginc/bkrcast). This is a public repository and primarily contains scripts/programs and configuration files.
  * Clone the [BKRCast inputs repository] (https://github.com/RSGInc/BKRCastInputs). Due to large file sizes this repository will take some time download all the files to your machine. This is a private repository and as name suggests contains input files.

1. Copy files under `inputs\supplemental\trips` to `outputs\supplemental`
1. Update [input_configuration.py](https://github.com/RSGInc/BKRCast/blob/master/input_configuration.py) and [input_configuration_simple.py](https://github.com/RSGInc/BKRCast/blob/master/input_configuration_simple.py):

  * Set ‘main_inputs_folder’ to the inputs folder on your machine
  * Set ‘daysim_code’ to the daysim folder on your machine

  ![Update input_configuration.py](images/update_input_config.png)

  ![Update input_configuration_simple.py](images/update_input_config_simple.png)

## Model Run Settings
Several model run settings are available in [input_configuration.py](https://github.com/RSGInc/BKRCast/blob/master/input_configuration.py) and can be changed as desired.

For example:
* **DaySim household sampling rate:** the rate can be updated using ‘pop_sample’. Where a sampling rate is represented as 1 in X (10 means 1/10 = 0.10). Sampling rates are provided for three feedback iterations.
* **Synthetic population sampling by district:** the sampling method can be changed using ‘sampling option’. Five sampling options are available to choose from and are provided in ‘pop_sample_district’ (each option is a column).
* **Number of assignment iterations:** the assignment iterations are provided through ‘max_iteration_list’. The setting contains values for each of the three feedback iterations.

![Settings in input_configuration.py](images/settings_input_config.png)

A full list of settings available are [here](Input Configuration Settings).
