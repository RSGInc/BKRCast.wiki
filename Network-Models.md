This section describes two common network models used in a travel model:
* [Network Assignment]()
* [Network Skimming]()

# Network Assignment
A network assignment model estimates volume on each link in the transportation system for both highway and transit modes. In addition, the model generates specific performance measures, such as congested speed or travel time on a highway link or the boardings and alightings on a transit roue. Network assignment is performed separately for each mode (auto and transit) and time period.

## Highway Assignment
BKRCast has four highway assignment period:

|Period|Duration (hr)|Start Time| End Time|Label in Emme|
|:-----|:------|:------|:------|:-----------|
|AM | 3 |6:00 AM| 9:00 AM| 6to9
|MD | 6.5 |9:00 AM| 3:30 PM| 9to1530
|PM | 3 |3:30 PM| 6:30 PM| 1530to1830
|EV | 11.5 |6:30 PM| 6:00 AM| 1830to6



## Transit Assignment
BKRCast has four transit assignment period:

|Period|Duration (hr)|Start Time| End Time|Label in Emme|
|:-----|:------|:------|:------|:-----------|
|AM | 3 |6:00 AM| 9:00 AM| 6to9
|MD | 6.5 |9:00 AM| 3:30 PM| 9to1530
|PM | 3 |3:30 PM| 6:30 PM| 1530to1830
|EV | 3.5 |6:30 PM| 6:00 AM| 1830to6

The evening period is assumed to have only 3.5 hours of service, till 10:00 PM.

# Network Skimming

