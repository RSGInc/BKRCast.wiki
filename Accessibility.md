# Parking
If the [`base_year`](https://github.com/bellevuewa/BKRCast/blob/143c9a7afc6a648050690b3fe92d170a3cadcde9/input_configuration.py#L16)is not equal to [`scenario_name`](https://github.com/bellevuewa/BKRCast/blob/143c9a7afc6a648050690b3fe92d170a3cadcde9/input_configuration.py#L17), daily and hourly parking cost residing in the parcel file will be updated by a script named [`update_parking.py`](https://github.com/bellevuewa/BKRCast/blob/master/scripts/utils/update_parking.py), which is located in `scripts\utils` folder. New parking costs are provided by two external files. File names and formats are shown as follows.  

Input File | Location | Description
-----------|----------|-------------
[daily_parking_costs.csv](https://github.com/bellevuewa/BKRCast/wiki/File-Format#daily_parking_costscsv)  | inputs\ | new daily parking cost by ensemble
[hourly_parking_costs.csv](https://github.com/bellevuewa/BKRCast/wiki/File-Format#hourly_parking_costscsv) | inputs\ | new hourly parking cost by ensemble
[parking_gz.csv](https://github.com/bellevuewa/BKRCast/wiki/File-Format#parking_gzcsv) | inputs\ | EMME ensemble (gz) for parking cost 

At this time, PSRCTAZ and its ensemble gz are used to relate parcel file and new parking cost. It is because PSRC has defined districts of parking cost and our BKRCast TAZ outside of Eastside area are too big to incorporate PSRC's parking cost district. It can be changed later.  

Daily and hourly parking spaces (`PARKDY_P` and `PARKHR_P`) will not be updated by `update_parking.py`. This information needs to be manually updated in parcel file. For parcels in districts with non-zero parking costs, each parcel is assumed to have minimum number of parking spaces. For now, **region-wide average parking space per parcel** is assumed for parcels with zero parking spaces and non-zero parking cost.  


# Accessibility






