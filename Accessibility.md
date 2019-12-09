# Parking
If the [`base_year`](https://github.com/bellevuewa/BKRCast/blob/143c9a7afc6a648050690b3fe92d170a3cadcde9/input_configuration.py#L16)is not equal to [`scenario_name`](https://github.com/bellevuewa/BKRCast/blob/143c9a7afc6a648050690b3fe92d170a3cadcde9/input_configuration.py#L17), daily and hourly parking cost residing in the parcel file will be updated by a script named [`update_parking.py`](https://github.com/bellevuewa/BKRCast/blob/master/scripts/utils/update_parking.py), which is located in `scripts\utils` folder.  

File | Description
-----|-------------
daily_parking_costs.csv | daily parking cost by ensemble
hourly_parking_costs.csv | hourly parking cost by ensemble

Format for daily_parking_costs.csv  

Column | Description
-------|--------------
ENS | EMME ensemble gz
DAY_COST | daily parking cost

Format for hourly_parking_costs.csv  

Column | Description
-------|--------------
ENS | EMME ensemble gz
HR_COST | hourly parking cost


