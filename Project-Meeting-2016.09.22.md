## Model development update
  - Skimming, Daysim demand, and supplemental models are running
  - Using new BKR network and zone system
  - Using PSRC's OSM-based shorest paths file as well
  - ~40 minutes for skims, ~5 hours for Daysim, ~15 minutes supplemental models
  - We ran PSRC's built-in model summaries - tours rates, trip length freqs, mode shares, assignment volumes - and nothing looks terrible (i.e. something is wrong in the model setup)
  - Still need to correct a few inputs and re-run the entire setup (see Input Data Development below)
  - Will package up and send to BKR to run when ready
  - Will commit revisions/updates to scripts, programs, etc to this BKRCast repository when ready

## Input Data development 
  - We will keep BKR's dummy zones for now and setup EMME and Daysim to allow for them
  - There are 4 TAZs with no parcels - BKR will review and likely drop these TAZs since it is easier than adding parcels
  - There are some inconsistencies in the BKR link speeds and VDFs, including connectors.  BKR review.
  - IXXI fractions table (which is share of workers coming and going from the model region) is all 0s
     - PSRC will update and then we will use for BKRCast
     - PSRC will update using CTPP / JTW
     - Somewhat accounted for by the supplemental external model ; need to be careful about double counting
  - taz index externals column is used for OD district to district balancing in SoundCast so we will update for BKR 
  - BKR will prepare TAZ terminal times
  - PSRC prohibits truck productions and attractions in the Seattle CBD; we will do the same for BKRCast
  - PSRC to send along the mf.hhemp columns names since this file is used in the supplemental models
  - Daysim has offstreet parking per-day and per-hour spaces and price per-day and per-hour; Daysim has a free park at work model
  - BKR will review the parcel file (buffered_parcels.dat text file for PSRC) in ArcGIS to make sure they are comfortable with all the various inputs
  - Mark to send latest parcel file documentation
  - PSRC to check on using the LODES-based employment data instead

## Employment data
  - Need employment data at the TAZ level as well for the supplemental models

## Next steps
  - Integrate population sampler
  - Switch from 12 to 4 time periods