
## System Setup
IF you are using EMME 4.7, please follow instructions on this [page](https://github.com/bellevuewa/BKRCast/wiki/BKRCast-Setup-Anaconda3). Instructions on this page are only applicable to Bentley OpenPath EMME24.0 or above.  

### Step 1: Install Bentley OpenPath EMME24.01 64-bit 
### Step 2: Install Anaconda 3
* Download Anaconda 3 from [Anaconda3-2024.10-1-Windows-x86_64](https://repo.anaconda.com/archive/Anaconda3-2024.10-1-Windows-x86_64.exe). 
* Install Anaconda 3. Use all default settings except the installation location. Anaconda should be installed directly under `C:\Users\[user_name]`.
![image](https://github.com/user-attachments/assets/0fd651b0-d5c9-404b-be2f-b6a0cc1d17e6)

### Step 3: create a virtual environment named BKRCast  
Exercise patience during these steps.  

### Step 4: Install Quarto
* Download Quarto from [Quarto-1.8.25-win.msi](https://github.com/quarto-dev/quarto-cli/releases/download/v1.8.25/quarto-1.8.25-win.msi). 
* Install Quarto. Use all default settings. 

a. Create virtual environment named BKRCast  
`conda create --name BKRCast python=3.11.7`  
`conda activate BKRCast`   

The BKRCast virtual environment folder is located in `[anaconda_installation_folder]\envs\BKRCast`.  

b. Install numpy 1.26.2  
`conda install numpy=1.26.2`  

c. Install pandas 2.0.2  
`conda install pandas=2.0.2 -c conda-forge`  

d. Install geopandas using pip.    
`pip install geopandas`  
The current geopandas is 1.0.1. Installation through conda does not work well with the conda virtual environment and EMME packages.   

e1. Install scipy  
`conda install scipy=1.14.1`  
Newer version of scipy could cause unexpected crash due to incompatible version with numpy 1.26.2.  

e2. Install pandana  
`conda install pandana -c conda-forge`  
  
f. Install h5py   
`conda install h5py -c conda-forge`  

g. Install toml  
`conda install toml -c conda-forge`   

h. Install xlsxwriter  
`conda install xlsxwriter -c conda-forge`   

i. Install openpyxl  
`conda install openpyxl -c conda-forge`  

j. Install jenkspy  
`conda install jenkspy -c conda-forge`  

k. Install Plotly  
`pip install plotly==5.24.1`  

The packages to be installed below are only used when calculating cumulative slopes.  
l. Install rasterio
`pip install rasterio`  
The tested version is 1.4.3.  

m. Install rasterstats
`pip install rasterstats`  
The tested version is 0.20.0.  

n. Install PyQt6  
`conda install pyqt`  
The tested version is PyQt6 6.7.1.  
  

### Step 5: Activate the virtual environment by using this command line:  
`conda activate BKRCast`  
If you want to exit the BKRCast virtual environment, run the command line:  
`conda deactivate`

### Step 6: Change python path in EMME to the BKRCast virtual environment
* Open EMME Desktop
* Go to Tools → Application Options → Modeller
![Setup EMME](images/setup_emme.png)
* Change **Python Path** to the **BKRCast** environment folder that was created in Step 3. For example, `C:\Users\hdong\Anaconda3\envs\BKRCast`.
* Select Install Package or Update Modeller Package and click OK.
* Go to BKRCast virutal environment `BKRCast\Lib\site-packages`. Verify emme.pth file has been copied to this location. Otherwise, manually copy this file [Emme Path]\emme.pth to `env\BKRCast\Lib\site-packages`.
* Close Emme.

### Step 7: Change Windows system path environment variable
Right click the `Start` icon and select `Settings`. In the right column, click on `Advanced system settings`, followed by `Environment Variables`. Double click on `Path` under `System variables` section.  Incorporate the following paths into the path variable.  
        `C:\Users\hdong\Anaconda3\envs\BKRCast\Library\bin` 

![system_variable](images/system_variable.PNG)
![path_variable](images/path_variable.PNG)

### Step 8: Create `PYTHONPATH` system variable.  
Set paths (similar as below) to `PYTHONPATH`. Your paths will be different.  
`%EMMEPATH%\programs;%EMMEPATH%\Python311\modeller;C:\Users\hdong\Anaconda3\envs\BKRCast\Library\bin;C:\Users\hdong\Anaconda3\envs\BKRCast;C:\Users\hdong\Anaconda3\envs\BKRCast\Library\mingw-w64\bin;C:\Users\hdong\Anaconda3\envs\BKRCast\Library\usr\bin;C:\Users\hdong\Anaconda3\envs\BKRCast\Scripts;C:\Users\hdong\Anaconda3\envs\BKRCast\bin;C:\Users\hdong\Anaconda3\condabin`
![PYTHONPATH](images/PYTHONPATH.png)

### Step 9: Test
Open anaconda powershell prompt window.  Run the following command lines.  
_Attention: Anaconda may automatically create a shortcut to the BKRCast virtual environment. Do not use it. It may or may not work. Always start from Anaconda prompt window._  
`conda activate BKRCast`  
`cd d:\`  
`python`  
`import inro.emme.desktop.app`  
`import inro.modeller`  
`import geopandas`  
`import fiona`  
If no error message appears, the Emme packages have been successfully installed in anaconda.  

**Errors Related to "module os has no attribute 'add_dll_directory'"**  
You might encounter an error similar to the following:  
![image](https://github.com/user-attachments/assets/ebaa148b-b75e-4064-87bc-a1a1dceac6a2)
The error is most likely caused by incompatibility with fiona. The compatible version is 1.9.4. To verify, run the following command in BKRCast virtual environment.  
`conda list fiona`  

If fiona is version 1.9.5 or newer, it confirms the incompatibility. To resolve this issue, follow these steps:  
`pip uninstall fiona`  
`pip install fiona==1.9.4`

If you see messages like the ones in this screenshot, it means fiona 1.9.4 is already installed somewhere (likely as part of EMME installation). In this case, you can skip the fiona installation step. 
![image](https://github.com/user-attachments/assets/1c75f5fd-ea07-4d04-9393-7f7e2654db51)

Now you can test it in BKRCast virtual environment again.  
`python`
`import fiona`

**Errors Related to 'Some dll is not loaded'**  
If you encounter an error message saying **some dll is not loaded**, first make sure the environmental variables are configured correctly (e.g., _%EMMEPATH%\programs;%EMMEPATH%\Python311\modeller_ are included in PYTHONPATH, not in PATH). If the error still exists, try this additional step below:

* Create a text file named `set_path_for_BKRCast.bat` in the root directory of D drive. 
* Add the following two lines to this batch file.  
`set EMMEPATH=C:\Program Files\Bentley\OpenPaths\EMME 24.00.00`  
`set PATH=%EMMEPATH%\programs;%EMMEPATH%\Python311\modeller;%PATH%`

This batch file ensures that Python package search commence from EMME installation, preventing potential issues where certain packages might remain undiscovered, leading to unexpected errors.  



Attempt to launch EMME modeler. If it opens smoothly without any complications, you have successfully configured teh Ananconda BKRCast environmnet.

## Optional software tools 
### Git 
Download Git from https://git-scm.com/download/win. Choose latest 64-bit Windows version. Follow the installation instructions to complete installation. 

### Git Credential Manager
It is recommended to download and install [git credential manager for Windows](https://github.com/Microsoft/Git-Credential-Manager-for-Windows/releases/tag/v1.16.1).

### TortoiseGit 
Download TortoiseGit from https://tortoisegit.org/download/. Choose latest 64-bit version. Follow the installation instruction to complete installation. 

### Notepad++
Notepad++ is a powerful open source text editor. [here](https://notepad-plus-plus.org/downloads/) is the download link.

## Model Setup

The following steps are recommended to set up the BKRCast model on a machine:

1. Download setup:
  * Open command prompt window (console mode). Change current directory to the working directory.
  * Run command `git clone https://github.com/bellevuewa/BKRCast`. This command is to clone the [BKRCast repository](https://github.com/bellevuewa/BKRCast). This is a public repository and primarily contains scripts/programs and configuration files.   
    [Daysim](https://github.com/RSGInc/DaySim/wiki) is installed in daysim_2019 subfolder. The current Daysim version BKRCast is using is 2.2.0-beta.427.
  * Get the BKRCast input files. Save input files under BKRCast/inputs. We no longer keep BKRCastInputs on GitHub. 

2. Update [input_configuration.py](https://github.com/bellevuewa/BKRCast/blob/master/input_configuration.py):
  * Under BKRCast root folder, open input_configuration.py in a text editor.
  * Set `project_folder` to the BKRCast folder on the target machine
  * Set `parcels_file_folder` to the directory of the primary parcel file

  ![Update input_configuration.py](images/update_input_config.png)

The following tree diagram represents a BKRCast model directory that is ready for a model run based on the aforementioned setup guidance.

![BKRCast Model Directory](images/bkrcast_directory_tree.png)
