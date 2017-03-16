There are two sets of system requirements to run the BKRCast model:
* [Hardware](https://github.com/RSGInc/BKRCast/wiki/System-Requirements#hardware)
* [Software](https://github.com/RSGInc/BKRCast/wiki/System-Requirements#software)

## Hardware
The following are recommended minimum hardware requirements for running the BKRCast model:
* 8 CPUs
* 32 GB RAM
* 120 GB disk space

## Software
The following are recommended minimum software requirements for running the BKRCast model:

### Operating System
* Window 7 or higher, 64-bit only

### Emme
* Emme 4.2.3 or higher, with license capable of processing at least 2,000 zone matrices

Emme is used to provide highway and transit network assignment and skimming procedures. Emme is also used to manipulate matrices of travel demand.

### Anaconda Python
* Download and install Anaconda Python 2.7 or higher from [here](http://www.continuum.io/downloads)
* Install `pandana` using `pip install pandana` on a command prompt

Anaconda Python libraries are used to run Emme tools and to perform various data manipulations.

### DaySim
* Get the latest DaySim code from [here](https://github.com/RSGInc/DaySim)
* Create an executable using the instructions provided [here](https://github.com/RSGInc/DaySim/wiki#quick-start)
* Copy the DaySim executable and other supporting files into the DaySim folder within the BKRCast working directory

DaySim is an activity-based (AB) travel demand model. DaySim simulates 24-hour itineraries for individuals with spatial resolution as fine as individual parcels and temporal resolution as fine as single minutes. DaySim can generate  outputs at the level of resolution required as input to dynamic traffic simulation. DaySim’s predictions in all dimensions (activity and travel generation, tours and trip-chaining, destinations, modes, and timing) are sensitive to travel times and costs that vary by mode, origin–destination path, and time of day. As a result, DaySim uses the improved network travel costs and times output from a dynamic traffic simulator as inputs. DaySim captures the effects of travel time and cost upon activity and travel choices. These effects are balanced across modes and times of day and are consistent with the econometric theory of nested choice models.

### R
* Download R from [here](http://cran.revolutionanalytics.com/) and install by following [these](https://cran.r-project.org/doc/manuals/r-release/R-admin.html) instructions.

R is primarily used to process and summarize DaySim outputs. Various summaries are prepared for submodel outputs such as auto ownership, tour/trip modes, and times, among others. Summaries are written out to Excel spreadsheets that are then used in calibration and validation of the AB travel demand model.

### GitHub
* Download and install [Git for Windows](https://git-scm.com/download/win) and [Git Large File Storage (LFS)](https://git-lfs.github.com/)

It is recommended to have Git for Windows and Git Large File Storage (LFS) installed for downloading the latest model setup as the model setup and inputs are versioned in a [GitHub repository](https://github.com/rsginc/bkrcast).
