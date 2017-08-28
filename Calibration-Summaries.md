Follow the instructions below to run DaySim calibration summaries using the setup [here](https://github.com/RSGInc/BKRCast/tree/master/daysim_summaries):
1. Install [R](https://cran.revolutionanalytics.com/) and [R Studio](https://www.rstudio.com/products/rstudio/download/).
1. Install Java. If you are using 64-bit R, be sure to install 64-bit Java. If you are not sure which R you are using, install both 32-bit and 64-bit Java on your computer.
1. Install required R libraries by using the following commands in R console:
    
    `install.packages("XLConnect")`

    `install.packages("descr")`

    `install.packages("Hmisc")`

    `install.packages("data.table")`

    `install.packages("plyr")`

     Note: Package `XLConnect` also installs dependency `XLConnectJars` which requires Java on the machine.
 
1. Update “Daysim_output_config.R” by updating file path for DaySim outputs and survey data
![](images/Daysim_summary_setting_1.png)
1. Update “main.R” at Line 18 for the working directory
![](images/Daysim_summary_setting_2.png)

1. Open “main.R” in R Studio, SELECT all code and click “Run”, otherwise it only runs the current line.

Summaries are produced in “output” folder.
