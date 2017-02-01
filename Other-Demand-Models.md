The supplemental models in the BKRCast are:
* Bike Model
* [Truck Model](https://github.com/RSGInc/BKRCast/wiki/Other-Demand-Models#truck-model)
* External Demand
* Special Generators 
* Group Quarters

## Truck Model
The truck model defines a truck based on relative weight classes and separates light, medium, and heavy trucks for analysis purposes. The following general categories of trucks are used:

* **Light commercial trucks** - four or more tires, two axles, and less than 16,000 lbs. gross vehicle weight (this also includes non-personal use of cars and vans);
* **Medium trucks** - single unit, six or more tires, two to four axles and 16,000 to 52,000 lbs. gross vehicle weight; and
* **Heavy truck**s - double or triple unit, combinations, five or more axles, and greater than 52,000 lbs. gross vehicle weight.

The socioeconomic data used in the truck model are consistent with those data used in the passenger model, except that the employment data are stratified into more employment categories. The employment categories used in the truck model are:

* Agriculture/Forestry/Fishing
* Mining
* Construction
* Manufacturing (Products and Equipment)
* Transportation/Communication/Utilities
* Wholesale
* Retail
* FIRES
* Education and Government

### Trip Generation
Truck trip production and attraction rates are developed by truck type and industry, as below:

**Truck Trip Production Rates**

|Employment Category|Heavy| Medium| Light|
|:-----|----:|----:|----:|
|Agriculture/Forestry/Fishing| 0.2366| 0.0889| 0.4102
|Mining| 0.3405| 0.0889| 0.4102
|Construction| 0.0856| 0.0998| 0.4102
|Manufacturing – Products| 0.2661| 0.0858| 0.3466
|Manufacturing – Equipment| 0.0953| 0.0858| 0.3466
|TCU| 0.1075| 0.2079| 0.3466
|Wholesale| 0.1337| 0.2552| 0.3466
|Retail Trade| 0.0463| 0.1637| 0.3281
|FIRES| 0.0044| 0.0434| 0.1615
|Education and Government| 0.0068| 0.0297| 0. 1615
|Households| 0.0031| 0.0358| 0.0928

**Truck Trip Attraction Rates**

|Employment Category|Heavy| Medium| Light|
|:-----|----:|----:|----:|
|Agriculture/Forestry/Fishing| 0.0988| 0.2831| 1.3161
|Mining| 5.0897| 14.8073| 47.9052
|Construction| 0.0290| 0.0876| 0.2585
|Manufacturing – Products and Equipment| 0.0208| 0.0538| 0.2581
|TCU| 0.0378| 0.0998| 0.5082
|Wholesale| 0.0087| 0.0352| 0.1464
|Retail Trade| 0.0032| 0.0123| 0.0501
|FIRES| 0.0088| 0.0375| 0.1591
|Education and Government| 0.0073| 0.0160| 0.0966
|Households| 0.0071| 0.0385| 0.1732

Separate truck trips are added for three special generators as below:

**Daily Truck Trips for Special Generators**

|Area|Light|Medium|Heavy|
|:-----|----:|----:|----:|
|SR 167 Warehouses| 320| 460| 990| 
|Port of Seattle|-| - |5,890| 
|Port of Tacoma| -| - | 1,960

As the trip rates for trucks are based on a variety of data sources including both local and national data. Due to the variability of data availability locally and the strong differences between truck travel by region, a set of regional adjustment factors were calculated for truck production and attraction rates. These factors are as below:

**Truck Trip Adjustment Factors**

|Area|Light|Medium|Heavy|
|:-----|----:|----:|----:|
|Productions| 0.554| 0.309| 0.413
|Attractions| 0.749| 0.500| 1.375

### Trip Distribution
The distribution of truck trips relies upon an exponential friction factor for trip distribution. The skims utilized in truck trip distribution are the bi-directional generalized cost and distance skims for trucks. The bidirectional skims are calculated using the AM and transposed PM peak period skims from the assignment and skimming process. The table below shows the parameters used in truck trip distribution.

|Truck Type| Alpha| Beta| Impedance
|:-----|----:|----:|----:|
|Light | 0| -0.04585| AM/PM Cost/Dist
|Medium | 0 | -0.0053| AM/PM Cost/Dist
|Heavy | 0 | -0.00001| AM/PM Cost/Dist

## External Demand

## Special Generators

## Group Quarters
