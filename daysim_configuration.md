# Overview
This file contains settings for running DaySim. The settings are available in [daysim_configuration_template.properties](https://github.com/RSGInc/BKRCast/blob/master/daysim_configuration_template.properties). Here is a summary of settings available in the file:

* [sampling](#sampling) - household sampling. 
* [general path settings](#generalpathsettings) - general path settings such as working directory, output directory etc.
* [threading settings](#threadingsettings) - number of processes and batches
* [region specific and hdf5](#regionspecificandhdf5) - region specific dlls and turning on/off inputs in hdf5 format
* [roster impedance](#rosterimpedance) - roster and roster combination
* [all-street distance](#allstreetdistance) - all-street distance inputs
* [value of time](#valueoftime) - value of time bins
* [global settings](#globalsettings) - global settings for a DaySim run
* [debug settings](#debugsettings) - debug settings
* [shadow price settings](#shadowpricesettings) - work and school locations, and park and ride lots shadow prices
* [model run flags](#modelrunflags) - switches to run DaySim sub-models
* [random seed settings](#randomseedsettings) - random seeds
* [internal-external workers settings](#internalexternalworkerssettings) -  internal-external worker fractions for living and working
* [zones](#zones) - zone lists and district lookup
* [park and ride nodes](#parkandridenodes) - park and ride nodes
* [daysim output files](#daysimoutputfiles) - DaySim output text files
* [logsums](#logsums) - logsums
* [model coefficients](#modelcoefficients) - model coefficients and switches for which models to run
* [path impedance parameters](#pathimpedanceparameters) - path impedance parameters
* [path-type impedance coefficients](#pathtypeimpedancecoefficients) - path-type model impedance function coefficients
* [policy testing settings](#policytestingsettings) - policy testing settings such as mileage-based pricing, work at home share, transit pass etc.

A complete list of settings and their description is below. Note that a setting with a value starting with `$` is set before starting a daysim run.

#File Content

|Setting|Value|Description|
|-----|----|------|
|**<a name="sampling">Sampling</a>**| | |
|HouseholdSampling RateOneInX|$SAMPLE|The denominator of the fraction of households in the input sample to be simulated (e.g. 100 is for 1 / 100)
|HouseholdSampling StartWithY|1|The household number to simulate first (e.g. 2, in combination with 100 above would simulate HH 2, 102, 202, etc.)
|SamplingWeights SettingsType|SamplingWeights SettingsSimple|
|**<a name="generalpathsettings">General Path Settings</a>**| | |
|BasePath|inputs|Base directory. All DaySim inputs shall be stored.
|OutputSubpath|..\outputs|Output folder path. DaySim outputs will be generated in this directory.
|WorkingDirectory|..\working|Directory for other DaySim outputs. DaySim generates other outputs in this directory.
|WorkingSubpath| ..\working|Directory path for other DaySim outputs
|EstimationSubpath|..\estimation|If estimation mode, estimation directory path
|**<a name="threadingsettings">Threading Settings</a>**|
|NProcessors|48|Number of processors to be used
|NBatches|50|
|**<a name="regionspecificandhdf5">Region Specific and HDF5</a>**|
|ShouldRunInputTester|true|Flag to run DaySim input checks
|CustomizationDll|PSRC.dll|Region specific DLL
|HDF5SkimScaledAnd Condensed|true|
|HDF5Filename|hh_and_persons.h5|Synthetic population file name in HDF5 format. 
|HDF5Path|daysim_outputs.h5|Daysim outputs in HDF5 format
|ReadHDF5|true|Flag for reading HDF5 file. Should be set to `true` if any of the DaySim inputs is in HDF5 format.
|WriteTripsToHDF5|true|Flag for writing trips to a HDF5 file
|ImportParcels|true|Flag to import parcel file
|RawParcelPath|buffered_parcels.dat|Buffered parcel file name
|RawParcelDelimiter|32|Buffered parcel file delimiter (9=TAB, 32=space, 44=comma)
|**<a name="rosterimpedance">Roster Impedance</a>**|
|RosterPath|bkr_roster_more_no _toll.csv|Name of roster CSV file, including full directory path
|RosterCombinations Path|bkr-roster .combinations.csv|Name of valid roster combinations CSV file, including full directory path
|**<a name="allstreetdistance">All-Street Distance</a>**|
|UseShortDistance NodeToNode Measures|true |TRUE to use node-to-node distance in accessibility measures calculations
|UseShortDistance CircuityMeasures|false|TRUE to use circuity distance in accessibility measures calculations
|NodeDistanceReader Type|HDF5|Reader type for reading node-to-node distances
|NodeIndexPath|node_index_2014.txt|file name for the file providing, for every node id, starting and end record indices in node short distance file (NodeDistancePath)
|NodeIndexDelimiter|32|Delimiter of the node index file (9=TAB, 32=space, 44=comma)
|NodeDistances Path|node_to_node_distance _2014.h5|File name for the file providing short distances for node pairs
|MaximumBlending Distance|3|The maximum (network) distance for which short-distance blending should be used, in miles
|RawParcelNode Path |parcel_nodes_2014.txt|File name providing the nearest node id for a parcel
|RawParcelNode Delimiter | 32 |Delimiter of the input parcel node file (9=TAB, 32=space, 44=comma)
|**<a name="valueoftime">Value of Time</a>**|
|VotVeryLowLow | 12 |Boundary between VeryLow and Low VOT groups, in Monetary units per hour
|VotLowMedium | 24 |Boundary between Low and Medium VOT groups, in Monetary units per hour
|VotMediumHigh | 30| Boundary between Medium and High VOT groups, in Monetary units per hour
|VotHighVeryHigh | 40|Boundary between High and VeryHigh VOT groups, in Monetary units per hour
|**<a name="globalsettings">Global Settings</a>**|
|DataType | Default|Identifies the presence of client-specific household input data (currently only used for Actum)
|ChoiceModelRunner | Default| Type of choice model runner
|Settings | DefaultSettings|
| **<a name="debugsettings">Debug Settings</a>**|
|TraceSimulatedChoice Outcomes | false| TRUE to trace simulated choice outcomes
|TraceModelResult Validity | false| TRUE to trace model result
|InvalidAttempts BeforeTrace | 100 | 
|InvalidAttempts BeforeContinue | 4 | 
|ReportInvalidPerson Days | false |TRUE to report invalid person days during a run
|ShouldUse ShadowPricing | $SHADOW_PRICE|TRUE to apply shadow pricing for the Work Location and School Location models
|UsualWorkParcel Threshold | 5|Parcel-specific threshold used in the shadow price calculations of usual work location
|UsualSchoolParcel Threshold | 5|Parcel-specific threshold used in the shadow price calculations of usual school location
|UsualUniversity ParcelThreshold | 5 |Parcel-specific threshold used in the shadow price calculations of usual university location
|NumberOfParcels InReportDiffs | 10 |Control for printing out reporting on shadow price calculations
|UsualWork PercentTolerance | 5| Percentage tolerance to trigger work parcel shadow price adjustment
|UsualWork AbsoluteTolerance | 25| Absolute tolerance to trigger work parcel shadow price adjustment
|UsualSchool PercentTolerance | 5 |Percentage tolerance to trigger school parcel shadow price adjustment
|UsualSchool AbsoluteTolerance | 25 |Absolute tolerance to trigger school parcel shadow price adjustment
|UsualUniversity PercentTolerance | 5 |Percentage tolerance to trigger university parcel shadow price adjustment
|UsualUniversity AbsoluteTolerance |25 |Absolute tolerance to trigger university parcel shadow price adjustment
| **<a name="shadowpricesettings">Shadow Price Settings</a>**|
|ShadowPriceDelimiter | 9 |Delimiter of the shadow price files (9=TAB, 32=space, 44=comma)
|ShouldUse ParkAndRide ShadowPricing| true |TRUE to use park and ride shadow pricing in the model
|ParkAndRide ShadowPrice Delimiter| 9 |Delimiter of the park and ride shadow pricing file (9=TAB, 32=space, 44=comma)
|ParkAndRide ShadowPrice MaximumPenalty| -3.0 |
|ParkAndRide ShadowPriceTime Spread| 20 |
|ParkAndRide ShadowPriceStep Size| 0.15 |
|**<a name="modelrunflags">Model Run Flags</a>**|
|ShouldRunChoice Models | true |A toggle switch to run all choice models (TRUE can be overridden by switches below and by individual model switches)
|ShouldRun HouseholdModels | $RUN_ALL|A toggle switch to run household level models (used to perform partial runs, TRUE can be overridden by individual model switches)
|ShouldRun PersonModels | true |A toggle switch to run person level models (used to perform partial runs, TRUE can be overridden by individual model switches)
|ShouldRun PersonDayModels |  $RUN_ALL |A toggle switch to run person-day level models (used to perform partial runs, TRUE can be overridden by individual model switches)
|ShouldRunTour Models |  $RUN_ALL |A toggle switch to run tour level models (used to perform partial runs, TRUE can be overridden by individual model switches)
|ShouldRunTour TripModels | $RUN_ALL|A toggle switch to run trip level models (used to perform partial runs, TRUE can be overridden by individual model switches)
|ShouldRunSubtour Models | $RUN_ALL|A toggle switch to run sub-tour level models (used to perform partial runs, TRUE can be overridden by individual model switches)
|ShouldRunSubtour TripModels | $RUN_ALL |A toggle switch to run trip level models for sub-tours (used to perform partial runs, TRUE can be overridden by individual model switches)
|DestinationScale | 0 |
|ShowRunChoice Models Status | true |TRUE to show percent of households simulated on the screen during simulation
|ShouldRunRaw Conversion | true |If true, DAYSIM will convert and input all of the raw data files
| **<a name="randomseedsettings">Random Seed Settings</a>**|
|RandomSeed| 9 |Initial seed value for the random number generator
|ShouldSynchronize RandomSeed| true |If true, Daysim will use a seed for each person/tour/trip/model combination that depends only on the initial seed
| **<a name="internalexternalworkerssettings">Inernal-external Workers Settings</a>**|
|IxxiPath | bkr_worker _ixxifractions.dat |Input worker IXXI fractions file name|
|IxxiDelimiter | 9 |Delimiter for the input file (9=TAB, 32=space, 44=comma)
|IxxiFirstLineIsHeader | false |If true, DaySim expects a header record for this file (all other raw data' files have headers)
|**<a name="zones">Zones</a>**|
|ImportZones | true |If `true`, the zone file should be imported (always `true` if `ShouldRunRawConversion=true`)
|RawZonePath | TAZIndex.txt |Input zone index file name
|RawZoneDelimiter | 9 |The delimiter for the input zone index file (9=TAB, 32=space, 44=comma)
| **<a name="parkandridenodes">Park and Ride Nodes</a>**|
|ImportParkAndRide Nodes | true |If `true`, the raw file should be imported (always `true` if `ShouldRunRawConversion=true`)
|RawParkAndRide NodePath | p_r_nodes.csv |Input park and ride node file (If none given, the park and ride mode will not be available)|
|RawParkAndRide NodeDelimiter | 44 |The delimiter for the input file (9=TAB, 32=space, 44=comma)
|**<a name="daysimoutputfiles">DaySim Output Files</a>**|
|ImportHouseholds | true |
|OutputHousehold Path | _household.tsv |The full path name for the household output file
|OutputHousehold Delimiter| 9 |Delimiter for the household output file (9=TAB, 32=space, 44=comma)
|ImportPersons | true |
|OutputPersonPath| _person.tsv |Person output filename
|OutputPerson Delimiter| 9 |Delimiter for the person output file (9=TAB, 32=space, 44=comma)
|OutputHousehold DayPath | _household_day.tsv |
|OutputHousehold DayDelimiter | 9 |Household day output filename
|OutputPersonDay Path | _person_day.tsv |Person day output filename
|OutputPersonDay Delimiter | 9 |Delimiter for the person day output file (9=TAB, 32=space, 44=comma)
|OutputTourPath | _tour.tsv |Tour output filename
|OutputTourDelimiter | 9 |Delimiter for the tour output file (9=TAB, 32=space, 44=comma)
|OutputTripPath | _trip.tsv |Trip output filename
|OutputTripDelimiter | 9 |Delimiter for the trip output file (9=TAB, 32=space, 44=comma)
|OutputJointTour Delimiter | 9 |Delimiter for the join tour output file (9=TAB, 32=space, 44=comma)
|OutputJointTour Path | _joint_tour.tsv |Joint tour output filename
|OutputFullHalfTour Path | _full_half_tour.tsv | Full half tour output filename
|OutputFullHalfTour Delimiter | 9 |Delimiter for the full half tour output file (9=TAB, 32=space, 44=comma)
|OutputPartialHalf TourPath | _partial_half_tour.tsv |Partial half tour filename
|OutputPartialHalf TourDelimiter | 9 |Delimiter for the partial half tour output file (9=TAB, 32=space, 44=comma)
|ShouldOutputTDM TripList | false|
|**<a name="logsums">Logsums</a>**|
|ShouldLoadAggregate LogsumsFromFile | false |TRUE to read the aggregate logsums from a file generated by a previous run (otherwise they are re-calculated)
|ShouldOutput AggregateLogsums | true |TRUE to write the aggregate logsums to a file for a subsequent run 
|OutputAggregate LogsumsPath | aggregate_logsums.dat |File name to write out aggregate logsums 
|ShouldLoadSampling WeightsFromFile | false |TRUE to read the pre-calculated sampling weights from a file generated by a previous run (otherwise they are re-calculated)
|ShouldOutputSampling Weights |false |TRUE to write the pre-calculated sampling weights to a file for a subsequent run 
|OutputSampling WeightsPath | sampling_weights.dat |File name write out sampling weights
|WorkLocationModel SampleSize | 30 |The maximum number of destinations to be sampled for this model
|**<a name="modelcoefficients">Model Coefficients</a>**|
|WorkLocationModel Coefficients| coefficients/ WorkLocation Model.F12 |Path of the coefficient file for the work location model
|ShouldRunWork LocationModel| true |A toggle switch to run the work location model (can be used for partial runs, TRUE can be overridden by more general switches above)
|IncludeWorkLocation Model| true|FALSE to always exclude this model from the set of models to be run (not sure how this is different from ShouldRun?)
|SchoolLocationModel SampleSize | 30 |The maximum number of destinations to be sampled for this model
|SchoolLocationModel Coefficients | coefficients/ SchoolLocation Model.F12 | Path of the coefficient file for the school location model
|ShouldRunSchool LocationModel | true |A toggle switch to run the school location model (can be used for partial runs, TRUE can be overridden by more general switches above)
|IncludeSchool LocationModel | true |FALSE to always exclude this model from the set of models to be run (not sure how this is different from ShouldRun?)
|PayToParkAtWorkplace ModelCoefficients | coefficients/ PayToParkAt WorkplaceModel _psrcper1.F12 |Path of the coefficient file for the pay to park and workplace model
|ShouldRunPayTo ParkAtWorkplace Model | $RUN_ALL |A toggle switch to run the pay to park and workplace model (can be used for partial runs, TRUE can be overridden by more general switches above)
|IncludePayTo ParkAtWorkplace Model | true |FALSE to always exclude this model from the set of models to be run (not sure how this is different from ShouldRun?)
|TransitPassOwnership ModelCoefficients | coefficients/TransitPass OwnershipModel.f12 |Path of the coefficient file for the transit pass ownership model
|ShouldRunTransit PassOwnershipModel | $RUN_ALL |A toggle switch to run the transit pass ownership model (can be used for partial runs, TRUE can be overridden by more general switches above)
|IncludeTransit PassOwnershipModel | true |FALSE to always exclude this model from the set of models to be run (not sure how this is different from ShouldRun?)
|AutoOwnership ModelCoefficients | coefficients/ AutoOwnershipModel _psrcper1.f12 |Path of the coefficient file for the auto ownership model
|ShouldRun AutoOwnershipModel | $RUN_ALL |A toggle switch to run the auto ownership model (can be used for partial runs, TRUE can be overridden by more general switches above)
|IndividualPerson DayPatternModel Coefficients | coefficients/ IndividualPerson DayPatternModel.f12 |Path of the coefficient file for the individual person day pattern model
|ShouldRunIndividual PersonDayPattern Model | $RUN_ALL |A toggle switch to run the individual person day pattern model (can be used for partial runs, TRUE can be overridden by more general switches above)
|PersonExactNumberOf ToursModel Coefficients | coefficients/ PersonExactNumber OfToursModel _psrcper1.F12 |Path of the coefficient file for the person exact number of tours model
|ShouldRunPerson ExactNumberOf Tours Model | $RUN_ALL |A toggle switch to run the person exact number of tours model (can be used for partial runs, TRUE can be overridden by more general switches above)
|WorkTourDestination ModelSampleSize | 20 |Maximum number of destinations to be sampled forthe  work tour destination model
|WorkTourDestination ModelCoefficients | coefficients/ WorkTour DestinationModel _psrcper1.F12 |Path of the coefficient file for the work tour destination model
|ShouldRunWorkTour DestinationModel | $RUN_ALL |
|OtherTourDestination ModelSampleSize | 20 |Maximum number of destinations to be sampled for the other tour destination model
|OtherTourDestination ModelCoefficients | coefficients/ OtherTour DestinationModel.F12 |Path of the coefficient file for the tour destination model
|ShouldRunOtherTour DestinationModel | $RUN_ALL |A toggle switch to run the tour destination model (can be used for partial runs, TRUE can be overridden by more general switches above)
|WorkBasedSubtour GenerationModel Coefficients | coefficients/ Workbased SubtourGeneration Coefficients_SACOG -v1.5.F12 |Path of the coefficient file for the work-based sub-tour generation model
|ShouldRunWorkBased SubtourGeneration Model | $RUN_ALL |A toggle switch to run the work-based sub-tour generation model (can be used for partial runs, TRUE can be overridden by more general switches above)
|WorkTourMode ModelCoefficients | coefficients/ WorkTourMode Model.F12 |Path of the coefficient file for the work tour mode model
|ShouldRunWorkTour ModeModel | $RUN_ALL |A toggle switch to run the work tour mode model (can be used for partial runs, TRUE can be overridden by more general switches above)
|SchoolTourMode ModelCoefficients | coefficients/ SchoolTour ModeModel.F12 |Path of the coefficient file for the school tour mode model
|ShouldRunSchool TourModeModel | $RUN_ALL |A toggle switch to run the school tour mode model (can be used for partial runs, TRUE can be overridden by more general switches above)
|WorkBasedSubtour ModeModelCoefficients | coefficients/ WorkBasedSubtour ModeModel.F12 |Path of the coefficient file for the work-based sub-tour mode model
|ShouldRunWorkBased SubtourModeModel | $RUN_ALL |A toggle switch to run the work-based sub-tour mode model (can be used for partial runs, TRUE can be overridden by more general switches above)
|EscortTourMode ModelCoefficients | coefficients/ EscortTourMode Model.F12 |Path of the coefficient file for the escort tour model model
|ShouldRunEscort TourModeModel | $RUN_ALL |A toggle switch to run the escort tour model model (can be used for partial runs, TRUE can be overridden by more general switches above)
|OtherHomeBased TourModeModel Coefficients | coefficients/ OtherHomeBasedTour ModeModel.F12 |Path of the coefficient file for the other home based tour mode model
|ShouldRunOther HomeBasedTour ModeModel | $RUN_ALL |A toggle switch to run the other home based tour mode model (can be used for partial runs, TRUE can be overridden by more general switches above)
|WorkTourTime ModelCoefficients | coefficients/ WorkTourTime Model.F12 |Path of the coefficient file for the work tour time model
|ShouldRunWorkTour TimeModel | $RUN_ALL| A toggle switch to run the work tour time model (can be used for partial runs, TRUE can be overridden by more general switches above)
|SchoolTourTime ModelCoefficients | coefficients/ SchoolTourTime Model.F12 |Path of the coefficient file for the school tour time model
|ShouldRunSchool TourTimeModel | $RUN_ALL |A toggle switch to run the school tour time model (can be used for partial runs, TRUE can be overridden by more general switches above)
|OtherHomeBasedTour TimeModelCoefficients | coefficients/ OtherHomeBased TourTimeModel.F12 |Path of the coefficient file for the other home-based tour time model
|ShouldRunOther HomeBasedTour TimeModel | $RUN_ALL |A toggle switch to run the home-based tour time model (can be used for partial runs, TRUE can be overridden by more general switches above)
|WorkBasedSubtour TimeModelCoefficients | coefficients/ WorkbasedSubtour TimeModel.F12 |Path of the coefficient file for the work-based sub-tour time model
|ShouldRunWorkBased SubtourTimeModel | $RUN_ALL |A toggle switch to run the work-based sub-tour time model (can be used for partial runs, TRUE can be overridden by more general switches above)
|IntermediateStop GenerationModel Coefficients | coefficients/ IntermediateStop GenerationModel _psrcper1.F12 |Path of the coefficient file for the intermediate stop generation model
|ShouldRunIntermediate StopGenerationModel | $RUN_ALL |A toggle switch to run the intermediate stop generation model (can be used for partial runs, TRUE can be overridden by more general switches above)
|IntermediateStopLocation ModelSampleSize | 20 |The maximum number of destinations to be sampled for the intermediate stop location model
|IntermediateStopLocation ModelCoefficients | coefficients/ IntermediateStop LocationModel _psrcper1.F12 |Path of the coefficient file for the intermediate stop location model
|ShouldRunIntermediate StopLocationModel | $RUN_ALL |A toggle switch to run the intermediate stop location model (can be used for partial runs, TRUE can be overridden by more general switches above)
|TripModeModel Coefficients | coefficients/TripMode Model.f12 |Path of the coefficient file for the trip mode model
|ShouldRunTripMode Model | $RUN_ALL |A toggle switch to run the trip mode model (can be used for partial runs, TRUE can be overridden by more general switches above)
|TripTimeModel Coefficients | coefficients/TripTime Model.f12 |Path of the coefficient file for the trip time model
|ShouldRunTripTime Model | $RUN_ALL| A toggle switch to run the trip time model (can be used for partial runs, TRUE can be overridden by more general switches above)
|**<a name="pathimpedanceparameters">Path Impedance Parameters</a>**|
|PathImpedance_ PathChoiceScaleFactor | 1.5 |A scale factor for the coefficients of the path type models (the inverse of a logsum coefficient in upper level models)
|PathImpedance_ AutoOperating CostPerMile | 0.10 |Auto operating cost, in Monetary Units per Distance Unit
|PathImpedance_ TransitInVehicle TimeWeight | 1.0 |Relative weight on transit in-vehicle time in the transit and park and ride path type models
|PathImpedance_ TransitFirst WaitTimeWeight | 2.0 |Relative weight on transit first wait time in the transit and park and ride path type models
|PathImpedance_ TransitTransfer WaitTimeWeight | 2.0 |Relative weight on transit transfer wait time in the transit and park and ride path type models
|PathImpedance_ TransitNumber BoardingsWeight | 8.0 |Relative weight on transit number of boardings in the transit and park and ride path type models
|PathImpedance_ TransitDriveAccess TimeWeight | 2.0 |Relative weight on transit drive access in-vehicle time in the park and ride path type models
|PathImpedance_ TransitWalkAccess TimeWeight | 2.0 |Relative weight on transit walk access and egress times in the transit and park and ride path type models
|PathImpedance_ WalkTimeWeight | 2.5 |Relative weight on walk mode time in the walk path type model
|PathImpedance_ BikeTimeWeight | 2.5 |Relative weight on bike mode time in the bike path type model
|PathImpedance_ WalkMinutesPerMile | 20.0 |Factor to convert parcel-based transit walk access/egress distance into time (in minutes per distance unit)
|PathImpedance_ TransitWalkAccess DistanceLimit | 1.0 |Maximum parcel-based transit walk access or egress distance allowed for available transit paths
|PathImpedance_ TransitWalkAccess DirectLimit | 1.0 |Maximum parcel-based transit walk access or egress distance allowed for direct transit paths to be chosen over mixed paths
|PathImpedance_ TransitSingleBoarding Limit | 1.1 |Maximum number of parcel for a transit path to be considered a "direct path" (no transfers)
|PathImpedance_ AutoTolledPath Constant | 0.0 |Path type constant for an auto path that includes a non-zero toll cost (reflects extra resistance to paying tolls)
|PathImpedance_ AvailablePath UpperTimeLimit | 200.0 |Maximum total (unweighted) path travel time for a path to be considered as an available option
|PathImpedance_ TransitLocalBus PathConstant | 0.00 |Path type constant for transit local bus only paths
|PathImpedance_ TransitPremiumBus PathConstant | 0.0 |Path type constant for transit premium bus (possibly plus feeder) paths
|PathImpedance_ TransitLightRail PathConstant | 0.0 |Path type constant for transit light rail (possibly plus feeder) paths
|PathImpedance_ TransitCommuterRail PathConstant | 0.0 |Path type constant for transit commuter rail (possibly plus feeder) paths
|PathImpedance_ TransitFerry PathConstant | 0.0 |Path type constant for transit passenger ferry (possibly plus feeder) paths
|PathImpedance_ TransitUsePathType SpecificTime | true |A switch to use additional skims and weights to reflect transit submode-specific in-vehicle times (SACOG-specific)
|PathImpedance_ TransitPremiumBus TimeAdditiveWeight | 0.00 |An additive weight on premium bus submode-specific in-vehicle time (adds to TransitInVehicleTimeWeight)
|PathImpedance_ TransitLightRail TimeAdditiveWeight | -0.15|An additive weight on light rail submode-specific in-vehicle time (adds to TransitInVehicleTimeWeight)
|PathImpedance_ TransitCommuterRail TimeAdditiveWeight | -0.25|An additive weight on commuter rail submode-specific in-vehicle time (adds to TransitInVehicleTimeWeight)
|PathImpedance_ TransitFerryTime AdditiveWeight | -0.40|An additive weight on passenger ferry submode-specific in-vehicle time (adds to TransitInVehicleTimeWeight)
|PathImpedance_ BikeUseTypeSpecific DistanceFractions | false |A switch to use additional skims and weights to reflect bicycle distances on specific facility types (SACOG-specific)
|PathImpedance_ BikeType1Distance FractionAdditiveWeight | 0.0 |An additive weight on bike distance on Class 1 bike paths (adds to BikeTimeWeight, distance is converted to time)
|PathImpedance_ BikeType2Distance FractionAdditiveWeight | 0.0 |An additive weight on bike distance on Class 2 bike paths (adds to BikeTimeWeight, distance is converted to time)
|PathImpedance_ BikeType3Distance FractionAdditiveWeight | 0.0 |An additive weight on bike distance on Class 3 bike paths (adds to BikeTimeWeight, distance is converted to time)
|PathImpedance_ BikeType4Distance FractionAdditiveWeight | 0.0 |An additive weight on bike distance on Class 4 bike paths (adds to BikeTimeWeight, distance is converted to time)
|PathImpedance_ TransitUseFareDiscount Fractions | true |A switch (true/false) to use transit fare discount fractions based on person type and age
|PathImpedance_ TransitFareDiscount FractionChildUnder5 | 0.8 |Transit fare discount fraction for children under age 5
|PathImpedance_ TransitFareDiscount FractionChild5To15 | 0.5 |Transit fare discount fraction for children age 5 to 15
|PathImpedance_ TransitFareDiscount FractionHighSchool Student | 0.5 |Transit fare discount fraction for high school students (children age 16+)
|PathImpedance_ TransitFareDiscount FractionUniverity Student | 0.5 |Transit fare discount fraction for college students
|PathImpedance_ TransitFareDiscount FractionAge65Up | 0.5 |Transit fare discount fraction for adults age 65+
|PathImpedance_ TransitPassCost PercentChangeVersus Base | 0 |Policy input variable to change the cost of transit passes with respect to base year|
|**<a name="pathtypeimpedancecoefficients">Path-type Impedance Coefficients</a>**|
|Coefficients_ BaseCostCoefficient PerDollar | -0.15 |Base cost coefficient (per monetary unit), when income = BaseCostCoefficientIncomeLevel
|Coefficients_ BaseCostCoefficient IncomeLevel | 30000 |Household income level (monetary units per year) where the cost coefficient is the BaseCostCoefficient
|Coefficients_ CostCoefficient IncomePower_Work | 0.6 |Power function exponent to use for adjusting the cost coefficient for income, for work tours
|Coefficients_ CostCoefficient IncomePower_Other | 0.3 |Power function exponent to use for adjusting the cost coefficient for income, for non-work tours
|Coefficients_ MeanTimeCoefficient _Work | -0.03 |Mean time coefficient (/minute) for work tours
|Coefficients_ MeanTimeCoefficient _Other | -0.015 |Mean time coefficient (/minute) for non-work tours
|Coefficients_ StdDeviationTime Coefficient_Work | 0.8 |Standard deviation of the time coefficient (/minute) for work tours, when using random VOT distribution
|Coefficients_ StdDeviationTime Coefficient_Other | 1.0 |Standard deviation of the time coefficient (/minute) for non-work tours, when using random VOT distribution
|Coefficients_ HOV2CostDivisor _Work | 1.741 |Divisor for the cost coefficient for the HOV2 mode for work tours (to reflect cost-sharing)
|Coefficients_ HOV2CostDivisor _Other | 1.741 |Divisor for the cost coefficient for the HOV2 mode for non-work tours (to reflect cost-sharing)
|Coefficients_ HOV3CostDivisor _Work | 2.408 |Divisor for the cost coefficient for the HOV3+ mode for work tours (to reflect cost-sharing)
|Coefficients_ HOV3CostDivisor _Other | 2.158 |Divisor for the cost coefficient for the HOV3+ mode for non-work tours (to reflect cost-sharing)
|UseRandomVotDistribution | true|TRUE to randomly simulate a time coefficient for each tour, using a log-normal distribution 
|**<a name="policytestingsettings">Policy Testing Settings</a>**|
|Policy_ TestMilageBased Pricing|false|
|Policy_ CentsPerMile InAMPeak|30|
|Policy_ CentsPerMile InPMPeak|30|
|Policy_ CentsPerMile BetweenPeaks|15|
|Policy_ CentsPerMile OutsidePeaks|0|
|Policy_ AMPricingPeriod Start|360|
|Policy_ AMPricingPeriod End|539|
|Policy_ PMPricingPeriod Start|900|
|Policy_ PMPricingPeriod End|1079|
|Policy_ FractionIncrease InWorkAtHomeShare|0.0|
|Policy_ UniversalTransit PassOwnership|false|
|Policy_ UniversalTransit FareDiscountFraction|0.0|
|UrbanThreshold| 500 |