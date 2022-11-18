# Daysim Customization
[Daysim](https://github.com/RSGInc/DaySim) is an activity simulator developed by RSG, Inc. BKRCast and Soundcast use Daysim to generate resident travel throughout the region.

Daysim can be customized. For the details of Daysim customization, please read [document](https://github.com/bellevuewa/DaySim/wiki/Daysim-Customization) here.

# Location Choice Model
## Shadow Pricing

> In application, the work location and school location choice models do not constrain the 
> choice set to alternatives that have not yet been chosen. In other words, more workers can 
> select a parcel than there are jobs in that parcel. To resolve this inconsistency between 
> workers and jobs, Daysim has a shadow pricing procedure that works on each iteration of a 
> model run in each zone. If a zone is over-selected a negative term will be added to the 
> utility, so that in the next iteration it is less attractive. We have found that workers and jobs are 
> usually fairly well balanced after two to three iterations of running this procedure.  

[https://www.psrc.org/sites/default/files/2022-03/2015psrc-locationchoicemodels.pdf](https://www.psrc.org/sites/default/files/2022-03/2015psrc-locationchoicemodels.pdf)