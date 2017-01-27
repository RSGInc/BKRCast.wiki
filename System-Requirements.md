There are two sets of system requirements to run BKRCast model:
* [Hardware](https://github.com/RSGInc/BKRCast/wiki/System-Requirements#hardware)
* [Software](https://github.com/RSGInc/BKRCast/wiki/System-Requirements#software)

## Hardware
The following are recommended minimum hardware requirements for a BKRCast run:
* 8 CPUs
* 32 GB RAM
* 120 GB disk space

## Software

### Operating System
* Window 7 or higher, 64-bit only

### EMME
* EMME 4.2.3 or higher, with license capable of processing at-least 2000 zone matrices

Emme is used to provide highway and transit network assignment and skimming procedures, and is also used to manipulate matrices of travel demand.

### Anaconda Python
* Download and install Anaconda Python 2.7 or higher from [here](http://www.continuum.io/downloads)
* Install `pandana` using `pip install pandana` on a command prompt
* Copy the file `[Emme Path]\Python27\Lib\site-packages\Inro.pth` to Anaconda python install : `Anaconda2\Lib\site-packages`

Anaconda python libraries are used to run EMME tools and also to perform various data manipulations.

### DaySim
* Get the latest DaySim code from [here](https://github.com/RSGInc/DaySim)
* Create an executable using instructions [here](https://github.com/RSGInc/DaySim/wiki#quick-start)
* Copy the DaySim executable and other supporting files into the daysim folder under BKRCast working directory

DaySim is an activity based travel demand model. DaySim simulates 24-hour itineraries for individuals with spatial resolution as fine as individual parcels and temporal resolution as fine as single minutes, so it can generate  outputs at the level of resolution required as input to dynamic traffic simulation. DaySim’s predictions in all dimensions (activity and travel generation, tours and trip-chaining, destinations, modes, and timing) are sensitive to travel times and costs that vary by mode, origin–destination (OD) path, and time of day, so it can, in turn, effectively use as inputs the improved network travel costs and times output from a dynamic traffic simulator. DaySim captures the effects of travel time and cost upon activity and travel choices in a way that is balanced across modes and times of day and consistent with the econometric theory of nested choice models.


### R
* Download R from [here](http://cran.revolutionanalytics.com/) and install by following [these](Install R) instructions.

R is primarily used to process and summarize DaySim outputs. Various summaries are prepared for sub-model outputs such as auto ownership, tour/trip modes and times, etc. Summaries are written out to excel spreadsheets that are subsequently used in calibration and validation of the AB demand model.

### GitHub
* Download and install [Git for Windows](https://git-scm.com/download/win) and [Git Large File Storage (LFS)](https://git-lfs.github.com/)

As the model setup and inputs are versioned in a [GitHub repository] (https://github.com/rsginc/bkrcast), it is recommended to have Git for Windows and Git Large File Storage (LFS) installed for downloading the latest model setup.
