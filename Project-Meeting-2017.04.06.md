## PSRC household input file bug
  - In the PSRC specific part of DaySim, the software skips reading the hh expansion factor field and writes 1 instead. 
 Because of this, the population over/under-sampling isn’t quite working correctly.  This is issue [#110](https://github.com/RSGInc/DaySim/issues/110) in DaySim.
  - Because of this, the stochastic variation analysis needs to be redone.  The model doesn't need to be re-run, but the output trip lists need to be updated to include the household expansion factors.
  - 100% samples are fine since each HH is written with an expansion factor of 1.
  - @Ben to fix bug

## Documentation
  - Joe, from our proposal/documentation team, reviewed the wiki and had some comments.
  - @Nagendra to revise
  
## Calibration runs
  - Hu can now run the DaySim calibration summaries
  - @Nagendra to update Excel templates with proper labels
  - Waiting to complete the sampling analysis to do the calibration work

## Model setup 
  - Will write the calculated parcel buffering fields to a CSV file since we delete the parcel files [#23](https://github.com/RSGInc/BKRCast/issues/23)

## VPN access
  - ESD is sticking with their decision
  - So Bellevue will run the model and RSG will VPN in to the machine to setup model runs and download results
  - @Shuming to get VPN access setup