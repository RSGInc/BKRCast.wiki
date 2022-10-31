Supplemental module was updated in late 2022 to be consistent with Soundcast's implementation. The information below valid for BKRCast commit #7b5f827f21b0da3abe4256d131217a0ad7b4c75b or later. For earlier documentation, please click [this link](Auxiliary-Models).
***

Daysim model only estimate travels inside the four counties (PSRC region). Trips across the PSRC region limit line are not included in the daysim estimate but they have to be included as internal-external (IX), external-internal(XI) and external-external trips (XX). In addition, truck trips, military trips and airport trips are important components but they are beyond the capability of Daysim model. These missing components are made up through supplemental module. 


PSRC implemented supplemental module to address these missing pieces, and it has been incorporated into BKRCast model platform. The supplemental module is implemented in five scripts. 
`create_ixxi_work_trips.py`
`generation.py`
`distribute_non_work_ixxi.py`
`create_airport_trips.py`
`truck_model.py`

The following submodel components are included: 
* [IX/XI/XX trips](IXXIXX-Trips) 
* [Military Trips](Military)
* [Airport](Airport)
* [Trucks](#Trucks)

## IX/XI/XX Trips

### External Stations
Just like Soundcast, 18 external stations are defined in BKRCast. The table below are external locations.  

PSRC TAZ | BKRCastTAZ | Location
---------|------------|----------
3733 | 1511 | I-5 to Olympia
3734 | 1512 | SR 507 to Yelm
3735 | 1513 | SR 7 to Morton
3736 | 1514 | SR 706 to Longmire
3737 | 1515 | SR 123 S. of Cayuse Pass
3738 | 1516 | SR 410 E. of Cayuse Pass
3739|1517 | I-90 @ Snoqualmie Pass
3740 | 1518 | SR 2 to Stevens Pass
3741 | 1519 | SR 92 to Monte Carlo
3742 | 1520 | SR 530 N. of Darrington
3743 | 1521 | SR 9 N. of Arlington
3744 | 1522 | I-5 to Mount Vernon
3745 | 1523 | SR 530 N. Stanwood
3746 | 1524 | SR 532 to Camano Island
3747 | 1525 | Ferry to Whidbey Island
3748 | 1526 | Hood Canal Bridge
3749 | 1527 | SR 3 to Belfair
3750 | 1528 | SR 302 to Shelton

General methodology and daily counts at these locations can be found [here](https://github.com/psrc/soundcast/wiki/Externals).  

Interal-external (IE) work trips are given in the input file [`external_trip_distribution_bkr.csv`](https://github.com/bellevuewa/BKRCast/wiki/File-Formats#external_trip_distribution_bkrcsv), which was generated fromLEHD data 2014 by PSRC and reproduced to fit BKRCast specification. The external-internal (EI) work trips are not given but can be calculated by transposing the trip table.

The IE/EI trips will be scaled to `model_year` by a scaling factor, which is calculated by the ratio of `model_year`'s total jobs over that of 2014. The `model_year`'s total jobs and hhs are saved in the input file [`base_year_scaling.csv`](https://github.com/bellevuewa/BKRCast/wiki/File-Formats#base_year_scalingcsv).  The scaled EI/IE trip tables by SOV, HOV2, and HOV3 are exported to `external_work_tod_.h5`, where _tod_ is time of day in the selection of 'am, md, pm or ni'.  

Percent of workers in each TAZ that do not work in the region and percent of jobs in each TAZ that are occupied by workers from external are also calculated and exported to file [`bkr_workers_ixxifractions.dat`](https://github.com/bellevuewa/BKRCast/wiki/File-Formats#bkr_worker_ixxifractionsdat), which will be used in daysim's workplace location choice model.

## Military Trips
Total military jobs in `model_year` by parcel and adds them to government jobs and total jobs by parcel as well. The newly added military jobs are exported to `military_job_added.csv` in `outputs\supplemental` folder. 





## Trucks
Refer to [Soundcast's wiki page](https://github.com/psrc/soundcast/wiki/Trucks) for technical details.



