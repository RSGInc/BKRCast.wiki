Here is a list of files produced by the model in `outputs` folder under the master model directory:

|File Name|Description|
|----|-----------|
|**DaySim**|
|[_trip.tsv](https://github.com/RSGInc/BKRCast/wiki/Outputs#trip-file-_triptsv)|trips|
|[_tour.tsv](https://github.com/RSGInc/BKRCast/wiki/Outputs#tour-file-_tourtsv)|tours|
|[_person_day.tsv](https://github.com/RSGInc/BKRCast/wiki/Outputs#person-day-file-_person_daytsv)|person day pattern|
|[_household_day.tsv](https://github.com/RSGInc/BKRCast/wiki/Outputs#household-day-file-_household_daytsv)|household day pattern|
|[_person.tsv](https://github.com/RSGInc/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5)|persons|
|[_household.tsv](https://github.com/RSGInc/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5)|households|
|_full_half_tour.tsv|full half tours (empty)|
|_joint_tour.tsv|joint tours (empty)|
|_partial_half_tour.tsv|partial half tours (empty)
|daysim_outputs.h5|daysim outputs in HDF5 format|
|aggregate_logsums.*.dat|aggregate logsum files|
|archive_daysim_configuration.properties|daysim configuration file|
|archive_park_and_ride_shadow_prices.txt|park and ride shadow prices|
|[archive_shadow_prices.txt](https://github.com/RSGInc/BKRCast/wiki/Inputs#shadow-pricing)|shadow prices|
|**Others**||
|bike_volumes.csv|assigned bike volumes|
|bike_attr.csv|bike attributes|
|gq_prod_att.csv|group quarter productions and attractions|
|prod_att.csv|productions and attractions in the region|
|supplemental_summary.csv|supplemental models summary - under `outputs/supplemental`|
|**Summaries**| |
|WorkFAZReport.xslx|summary of work locations by FAZ|
|TimeChoiceReport.xlsx|daysim time of day model summary|
|LongTermReport.xlsx|long term choice models summary|
|DaySimDestChoiceReport.xlsx|destination choice model summary|
|ModeChoiceReport.xlsx|mode choice model summary|
|DayPatternReport.xlsx|day pattern model summary|
|DaysimReport.xlsx|daysim demand summary|
|landuse_summary.xlsx|landuse data (buffered parcel file) and synthetic population summary|

##DaySim

### Trip File (_trip.tsv)
The file is ASCII delimited with a header record.

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|hhno	|1 - 9999999	|The household ID number.  Values must be unique positive integers, and should be in ascending order. Must be present in the Household file.
|pno	|1 – 99	|The person sequence number within the household. Values must be unique positive integers within a household, and match the hhno/pno combinations in the Person file  
|day	|1 – 99	|The survey day sequence, if using multi-day survey data, or if DaySim were programmed to simulate multiple days per household (which is not a current feature).
|tour	|1 – 99	|The tour sequence within the person-day.  Must match a tour present for the person-day in the Tour file. 
|half	|1 –2	|The half tour (1=to the destination, 2=from the destination)
|tseg	|1 - 99	|The trip sequence number within the half tour.
|tsvid	|1 - 99	|Links to a travel survey trip ID (not relevant in application mode)
|opurp	|0 – 10	|The purpose at the trip origin (0=home, 1=work, 2=school, 3=escort, 4=personal business (& medical), 5=shopping, 6=meal, 7=social (& recreation), 8=recreation (H version only) 9=medical (H version only), 10=change mode at a park and ride lot
|dpurp	|0 – 10	|The purpose at the trip destination (0=home, 1=work, 2=school, 3=escort, 4=personal business (& medical), 5=shopping, 6=meal, 7=social (& recreation), 8=recreation (H version only) 9=medical (H version only), 10=change mode at a park and ride lot
|oadtyp	|1 – 6	|Trip origin address type (1=home, 2=usual work location, 3=usual school location, 4=other location in region, 5=out of region/missing (survey data only), 6=inserted change mode location for park and ride
|dadtyp	|1 – 6	|Trip dest. address type (1=home, 2=usual work location, 3=usual school location, 4=other location in region, 5=out of region/missing (survey data only), 6=inserted change mode location for park and ride
|opcl	|-1 - 9999999	|Trip origin parcel ID. Must be a valid parcel ID present in the Parcel file. 
|otaz	|-1 - 9999999	|Trip origin zone ID. Must be a valid zone ID present in the Zone file. 
|dpcl	|-1 - 9999999	|Trip destination parcel ID. Must be a valid parcel ID present in the Parcel file. 
|dtaz	|-1 - 9999999	|Trip destination zone ID. Must be a valid zone ID present in the Zone file. 
mode	|1 - 8	|Trip mode (1=walk, 2=bike, 3=sov, 4=hov 2, 5=hov 3+, 6=walk to transit, 7=park and ride, 8=school bus, 9=other – survey only) 
|pathtype	|1 - 8	|Trip path type (1=full network, 2=no-toll network, 3=local bus, 4=light rail, 5=premium bus, 6=commuter rail, 7=ferry) 
|dorp	|0 - 999	|For auto trips, 1=driver, 2=passenger; for transit trips, is set to the total walk access+egress time, in integer minutes 
|deptm	|0 – 1439	|The trip departure time, in minutes after midnight
|arrtm	|0 – 1439	|The trip arrival time, in minutes after midnight
|endacttm	|0 – 1439	|The end time of the destination activity, in minutes after midnight
|travtime	|-1 - 9999999	|The travel time by the trip mode and path type (a real number of minutes)
|travcost	|-1 - 9999999	|The travel cost by the trip mode and path type (a real number of dollars)
|travdist	|-1 - 9999999	|The network distance between the trip origin and destination (a real number of miles, SOV distance used for transit trips)
|trexpfac	|Real >= 0	|The expansion factor for the trip – a non-negative real number. (Is set equal to hhexpfac in application mode)

Relevant DaySim configuration parameters:
* OutputTripPath (string file name and path)
* OutputTripDelimiter (ASCII code, 9=tab, 32=space, 44=comma)

### Tour File (_tour.tsv)
The file is ASCII delimited with a header record.

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|hhno	|1 - 9999999	|The household ID number.  Values must be unique positive integers, and should be in ascending order. Must be present in the Household file.
|pno	|1 – 99	|The person sequence number within the household. Values must be unique positive integers within a household, and match the hhno/pno combinations in the Person file  
|day	|1 – 99	|The survey day sequence, if using multi-day survey data, or if DaySim were programmed to simulate multiple days per household (which is not a current feature).
|tour	|1 – 99	|The tour sequence within the person-day. 
|jtindex	|0 – 99	|Links to the sequence number of the tour in the JointTour file records for the HouseholdDay. (Only relevant for the H version of the models.)
|parent	|0 - 99	|If it is a work-based subtour, the “tour” sequence number of the “parent” work tour, otherwise 0.
|subtours	|0 - 99	|For home-based work tours, the number of work-based subtours made from the work activity of that tour.
|pdpurp	|1 - 9	|The tour primary destination purpose (1=work, 2=school, 3=escort, 4=personal business (& medical), 5=shopping, 6=meal, 7=social (& recreation), 8=recreation (H version only) 9=medical (H version only)
|tlvorig	|0 - 1439	|The time leaving the (sub)tour origin, in minutes after midnight
|tardest	|0 - 1439	|The time arriving at the (sub)tour destination, in minutes after midnight
|tlvdest	|0 - 1439	|The time leaving the (sub)tour destination, in minutes after midnight
|tarorig	|0 - 1439	|The time arriving back at the (sub)tour origin, in minutes after midnight
|toadtyp	|1 - 5	|Tour origin address type (1=home, 2=usual work location, 3=usual school location, 4=other location in region, 5=out of region/missing (survey data only)
|tdadtyp	|1 - 5	|Tour destination address type (1=home, 2=usual work location, 3=usual school location, 4=other location in region, 5=out of region/missing (survey data only)
|topcl	|-1 - 9999999	|Tour origin parcel ID. Must be a valid parcel ID present in the Parcel file. 
|totaz	|-1 - 9999999	|Tour origin zone ID. Must be a valid zone ID present in the Zone file. 
|tdpcl	|-1 - 9999999	|Tour destination parcel ID. Must be a valid parcel ID present in the Parcel file. 
|tdtaz	|-1 - 9999999	|Tour destination zone ID. Must be a valid zone ID present in the Zone file. 
|tmodetp	|1 - 8	|Tour main mode type (1=walk, 2=bike, 3=sov, 4=hov 2, 5=hov 3+, 6=walk to transit, 7=park and ride, 8=school bus, 9=other – survey only) 
|tpathtp	|1 - 8	|Tour main mode path type (1=full network, 2=no-toll network, 3=local bus, 4=light rail, 5=premium bus, 6=commuter rail, 7=ferry) 
|tautotime	|-1 - 9999999	|The one-way auto travel time between the origin and destination (a real number of minutes)
|tautocost	|-1 - 9999999	|The one-way auto toll cost between the origin and destination (a real number of dollars)
|tautodist	|-1 - 9999999	|The one-way auto travel distance between the origin and destination (a real number of miles)
|tripsh1	|1 - 99	|The number of trips segments on the half tour to the destination.
|tripsh2	|1 - 99	|The number of trips segments on the half tour from the destination.
|phtindx1	|0 - 99	|Links to the sequence number of the first half tour in the PartialHalfTour file records for the HouseholdDay. (Only relevant for the H version of the models.)
|phtindx2	|0 - 99	|Links to the sequence number of the second half tour in the PartialHalfTour file records for the HouseholdDay. (Only relevant for the H version of the models.)
|fhtindx1	|0 - 99	|Links to the sequence number of the first half tour in the FullHalfTour file records for the HouseholdDay. (Only relevant for the H version of the models.)
|fhtindx2	|0 - 99	|Links to the sequence number of the second half tour in the FullHalfTour file records for the HouseholdDay. (Only relevant for the H version of the models.)
|toexpfac	|Real >= 0	|The expansion factor for the tour – a non-negative real number. (Is set equal to hhexpfac in application mode)

Relevant DaySim configuration parameters:
* OutputTourPath (string file name and path)
* OutputTourDelimiter (ASCII code, 9=tab, 32=space, 44=comma)

### Person Day File (_person_day.tsv)
The file is ASCII delimited with a header record.

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|hhno	|1 - 9999999	|The household ID number.  Values must be unique positive integers, and should be in ascending order. Must be present in the Household file.
|pno	|1 – 99	|The person sequence number within the household. Values must be unique positive integers within a household, and match the hhno/pno combinations in the Person file  
|day	|1 – 99	|The survey day sequence, if using multi-day survey data, or if DaySim were programmed to simulate multiple days per household (which is not a current feature).
|beghom	|0 – 1	|A flag if the survey diary day begins at home. (Not currently relevant for application mode, where all days are simulated to begin at home.)
|endhom	|0 – 1	|A flag if the survey diary day ends at home. (Not currently relevant for application mode, where all days are simulated to end at home.)
|hbtours	|0 – 99	|The total number of home-based tour records predicted for the person-day.
|wbtours	|0 – 99	|The total number of work-based subtour records predicted for the person-day.
|uwtours	|0 – 99	|The total number of home-based work tours predicted to go to the usual workplace in the person-day
|wktours	|0 – 99	|The number of home-based work tours predicted in the person-day
|sctours	|0 – 99	|The number of home-based school tours predicted in the person-day
|estours	|0 – 99	|The number of home-based escort tours predicted in the person-day
|pbtours	|0 – 99	|The number of home-based personal business tours predicted in the person-day (also includes medical tours in the Default models)
|shtours	|0 – 99	|The number of home-based shopping tours predicted in the person-day
|mltours	|0 – 99	|The number of home-based meal tours predicted in the person-day
|sotours	|0 – 99	|The number of home-based social tours predicted in the person-day (also includes recreational tours in the Default models)
|retours	|0 – 99	|The number of home-based recreation tours predicted in the person-day. (Is only predicted by the H version of the models.)
|metours	|0 – 99	|The number of home-based medical tours predicted in the person-day. . (Is only predicted by the H version of the models.)
|wkstops	|0 – 99	|The number of home-based work stops predicted in the person-day
|scstops	|0 – 99	|The number of home-based school stops predicted in the person-day
|esstops	|0 – 99	|The number of home-based escort stops predicted in the person-day
|pbstops	|0 – 99	|The number of home-based personal business stops predicted in the person-day (also includes medical stops in the Default models)
|shstops	|0 – 99	|The number of home-based shopping stops predicted in the person-day
|mlstops	|0 – 99	|The number of home-based meal stops predicted in the person-day
|sostops	|0 – 99	|The number of home-based social stops predicted in the person-day (also includes recreational stops in the Default models)
|restops	|0 – 99	|The number of home-based recreation stops predicted in the person-day. (Is only predicted by the H version of the models.)
|mestops	|0 – 99	|The number of home-based medical stops predicted in the person-day.  (Is only predicted by the H version of the models.)
|wkathome	|0 – 1439	|The number of minutes spent working at home during the day. (Is only predicted by the H version of the models.)
|pdexpfac	|Real >= 0	|The expansion factor for the household-day – a non-negative real number. (Is set equal to hhexpfac in application mode)

Relevant DaySim configuration parameters:
* OutputPersonDayPath (string file name and path)
* OutputPersonDayDelimiter (ASCII code, 9=tab, 32=space, 44=comma)

### Household Day File (_household_day.tsv)
This file is mainly relevant for the “H” version of the DaySim models which has models of joint tour and half tour generation that do not belong to single persons in the household. This file is still produced in the Default version of the models, but contains no useful information.

The file is ASCII delimited with a header record.

|Field	        |Valid values	|Description|
|:------        | :--------------:| :---------|
|hhno	|1 - 9999999	|The household ID number.  Values must be unique positive integers, and should be in ascending order. Must be present in the Household file.
|day	|1 – 99	|The survey day sequence, if using multi-day survey data, or if DaySim were programmed to simulate multiple days per household (which is not a current feature).
|dow	|1 - 7	|The day of the week, which is relevant for survey data, but is not currently used in the DaySim models.
|jttours	|0 - 99	|The number of fully joint tour records output for the household. (Is set only in the H version of the DaySim models.)
|phtours	|0 - 99	|The number of partially joint half tour records output for the household. (Is set only in the H version of the DaySim models.)
|fhtours	|0 - 99	|The number of fully joint half tour records output for the household. (Is set only in the H version of the DaySim models.)
|hdexpfac	|Real >= 0	|The expansion factor for the household-day – a non-negative real number. (Is set equal to hhexpfac in application mode)

Relevant DaySim configuration parameters:
* OutputHouseholdDayPath (string file name and path)
* OutputHouseholdDayDelimiter (ASCII code, 9=tab, 32=space, 44=comma)