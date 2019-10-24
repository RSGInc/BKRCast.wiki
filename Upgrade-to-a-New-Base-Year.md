When time comes to upgrade to a new base year, the following steps are required.  
1. Update `parcels_urbansim.txt` file, including jobs, students, parking stalls and cost for short term and long term.
1. Update synthetic population file.
1. Update networks, including auto, transit, and non-motorized network.
1. Update [supplemental trips](https://github.com/bellevuewa/BKRCast/wiki/Auxiliary-Models#update-to-a-future-year).
1. Update screenline and local counts.  

In addition, the following update are optional.
1. Model coefficients.
1. Vehicle operating cost.  

Below is the update list.

Files | Description | Action
------|-------------|-------
parcels_urbansim.txt | land use | Update
hhs_and_persons.h5   | synthetic population | Update
emme_configuration.py | configuration file | Update
input_configuration.py | configuration file | Update
Coefficient Files | configuration files | Review
p_r_nodes.csv | park and ride capacity | Review
networks (roadway, turns, transit, shape) | network | Update
sc_headways.csv | transit headway file | Update
am_rdly.txt | network | Update
md_rdly.txt | network | Update
pm_rdly.txt | network | Update
ni_rdly.txt | network | Update
origin_tt.in | terminal time | Review
destination_tt.in | terminal time | Review
externals.csv | supplemental | Update
tazdata.in | supplemental | Update
am_roadway_tolls.in | toll | Review
md_roadway_tolls.in | toll | Review
pm_roadway_tolls.in | toll | Review
ni_roadway_tolls.in | toll | Review
bridge_ferry_flags.in | toll | Review
ferry_vehicle_fares.in | toll | Review
special_gen_heavy_trucks.in | Truck | Update
special_gen_light_trucks.in | Truck | Update
special_gen_medium_trucks.in | Truck | Update
medium_trucks_ie.in | Truck | Update
medium_trucks_ie.in | Truck | Update
medium_trucks_ee.in | Truck | Update
heavy_truck_ie.in | Truck | Update
heavy_truck_ei.in | Truck | Update
heavy_truck_ee.in | Truck | Update
tazdata.in | Truck | Update
am_fares_farebox.in | Transit Fare | Update
am_fares_monthly_pass.in | Transit Fare | Update
md_fares_farebox.in | Transit Fare | Update
md_fares_monthly_pass.in | Transit Fare | Update
transit_fare_zones.grt | Transit Fare | Review
