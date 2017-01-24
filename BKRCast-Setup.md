## System Setup

To prepare a machine for a BKRCast run, follow the following steps:

### Anaconda Python
* Install 64-bit Anaconda Python 2.7 from http://www.continuum.io/downloads
* Find your python install folder in windows file explorer and delete the folder ‘ply’ under ‘Ananconda2\Lib\site-packages’.

### EMME
* Install 64-bit version of EMME 4.2.3 or higher. Choose NO to EMME Python as the System Python
* Open EMME Desktop
* Go to Tools --> Application Options --> Modeller.

![Setup EMME](images/setup_emme.png)

* Change ‘Python path’ to point to your Anaconda install folder and click “OK”.
* Close EMME

### GitHub
* Install Git for Windows from https://git-scm.com/download/win
* Install Git Large File Storage (LFS) from https://git-lfs.github.com/
* Start Git LFS by entering “git lfs install” on a command line window:

![Start Git LFS](images/start_git_lfs.png)

## Model Setup
Follow the steps below to setup BKRCast on your machine:

1. Download Setup

  * Clone the BKRCast setup repository (https://github.com/rsginc/bkrcast). This is a public repository and primarily contains scripts/programs and configuration files.
  * Clone the BKRCast inputs (https://github.com/RSGInc/BKRCastInputs) repository. Due to large file sizes this repository will take some time download all the files to your machine. This is a private repository and as name suggests contains input files.

1. Copy files under ‘inputs\supplemental\trips’ to ‘outputs\supplemental’
1. Update ‘input_configuration.py’ and ‘input_configuration_simple.py’:

  * Set ‘main_inputs_folder’ to the inputs folder on your machine
  * Set ‘daysim_code’ to the daysim folder on your machine

  ![Update input_configuration.py](images/update_input_config.png)

  ![Update input_configuration_simple.py](images/update_input_config_simple.png)

This would complete the setup, however, input_configuration.py contains several model run settings that can be changed as desired. For example:
* DaySim household sampling rate can be updated in ‘pop_sample’. Where a sampling rate is represented as 1 in X (10 means 1/10 = 0.10). Sampling rates are provided for three feedback iterations.
* Synthetic population sampling by districts can be changed using ‘sampling option’. Five sampling options are available and are provided in ‘pop_sample_district’ (each option is a column).
* Number of assignment iterations per feedback iteration are provided through ‘max_iteration_list’. Values are provided for three feedback iterations.

![Settings in input_configuration.py](images/settings_input_config.png)
