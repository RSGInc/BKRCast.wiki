## Single Run
* Open a command prompt window and navigate to the BKRCast directory 
* Type `python run_bkrcast.py` on the command line and press Enter

![Start a Model Run](images/start_model_run.png)

## Multiple Run
It is fairly easy to setup multiple model runs in one Windows batch file (*.bat). Each model needs to be setup appropriately per the guide, before the batch file is run. Below is the sample of multi-run script.  
`cd BKRCast_Run19-S41`  
`python run_bkrcast.py`  
`cd ..`  
`cd BKRCast_Run19-S41-2`  
`python run_bkrcast.py`  

## Run Time
A full model run with three feedback iterations takes approximately 7.5 hours on a machine with 24 CPUs, two Intel Xeon E5-2690 v3 2.60 GHz processors, and 32 GB of RAM.

