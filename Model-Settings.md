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