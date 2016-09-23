## Model development update
  - Skimming, Daysim demand, and supplemental models are running
  - Using new BKR network and zone system
  - Using PSRC's OSM-based shorest paths file as well
  - Still need to correct a few inputs and re-run (see Input Data Development below)
  - Will package up and send to BKR to run when ready
  - Will commit revisions/updates to scripts, programs, etc to this BKRCast repo when ready

## Input Data development 
  - We will keep BKR's dummy zones for now and setup EMME and Daysim to allow for them
  - There are 4 TAZs with no parcels - BKR will review and likely drop these TAZs since it is easier than adding parcels
  - There are some inconsistencies in the BKR link speeds and VDFs, including connectors.  BKR review.
  - IXXI fractions table is all 0s; PSRC will update
  - Daysim has offstreet parking per-day and per-hour spaces and price per-day and per-hour; Daysim has a free park at work model
  - BKR will review the parcel file (buffered_parcels.dat text file for PSRC) in ArcGIS to make sure they are comfortable with all the various inputs
  - Mark to send latest parcel file documentation
  - PSRC to check on using the LODES-based employment data instead

## Employment data
  - Need employment data at the TAZ level as well for the supplemental models

## Next steps
  - Integrate population sampler
  - Switch from 12 to 4 time periods