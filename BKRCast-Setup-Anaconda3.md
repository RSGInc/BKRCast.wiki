
## System Setup
### Step 1: Install EMME4.7 64-bit 
### Step 2: Install Anaconda 3
* Download Anaconda 3 from [Anaconda3-2020.02-Windows-x86_64.exe](https://repo.anaconda.com/archive/Anaconda3-2020.02-Windows-x86_64.exe). 
* Install Anaconda 3. Use all default settings. 
### Step 3: create a virtual environment named BKRCast  
We used to install from YML. But recent developments have introduced potential issues. **From our latest experience, we recommend the following procedure. Note that the installations of 3b, 3c and 3d might exhibit slower speeds.** Exercise patience during these steps.  

### Step 4: Install Quarto
* Download Quarto from [Quarto-1.8.25-win.msi](https://github.com/quarto-dev/quarto-cli/releases/download/v1.8.25/quarto-1.8.25-win.msi). 
* Install Quarto. Use all default settings. 

a. Create virtual environment named BKRCast  
`conda create --name BKRCast --clone base`  
`conda activate BKRCast`   

The BKRCast virtual environment folder is located in `[anaconda_installation_folder]\envs\BKRCast`.  

b. Install geopandas  
`pip install geopandas`  
Need to install `geopandas` through pip.  

c. Install pandana  
`conda install pandana --channel conda-forge`  
![image](https://github.com/bellevuewa/BKRCast/assets/23224185/0adc88d1-9f6e-4b40-a474-ecf9bd0293a9)

  
d. Install service_identity  
`conda install service_identity`  
![image](https://github.com/bellevuewa/BKRCast/assets/23224185/bb61b9b4-4c2e-4fb9-893a-b4a9f4dd2680)
  
e. Install jenkspy  
`conda install -c conda-forge jenkspy`  
![image](https://github.com/bellevuewa/BKRCast/assets/23224185/fdb64e26-f2ab-40ec-9d9f-c1e48b18c9b5)

f. Install toml  
`conda install -c conda-forge toml`  

g. Install pyright
`conda install -c conda-forge pyright`  

h. Install PyQt  
`conda install pyqt=5.9.2`  

i. Install Plotly  
`pip install pyqt=5.24.1` 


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

## Step 7-9 may be optional. Complete them only if Step 10 fails.  

### Step 7: Change Windows system path environment variable
Right click the `Start` icon and select `Settings`. In the right column, click on `Advanced system settings`, followed by `Environment Variables`. Double click on `Path` under `System variables` section.  Incorporate the following paths into the path variable.  
        `C:\Users\hdong\Anaconda3\envs\BKRCast\Library\bin` 

![system_variable](images/system_variable.PNG)
![path_variable](images/path_variable.PNG)

### Step 8: Create `PYTHONPATH` system variable.  
Set paths (similar as below) to `PYTHONPATH`. Your paths will be different.  
`%EMMEPATH%\programs;%EMMEPATH%\Python37\modeller;C:\Users\hdong\Anaconda3\envs\BKRCast\Library\bin;C:\Users\hdong\Anaconda3\envs\BKRCast;C:\Users\hdong\Anaconda3\envs\BKRCast\Library\mingw-w64\bin;C:\Users\hdong\Anaconda3\envs\BKRCast\Library\usr\bin;C:\Users\hdong\Anaconda3\envs\BKRCast\Scripts;C:\Users\hdong\Anaconda3\envs\BKRCast\bin;C:\Users\hdong\Anaconda3\condabin`
![PYTHONPATH](images/PYTHONPATH.png)

### Step 9: Delete `sip.pyd` from `env\BKRCast\Lib\site-packages`.
The sip.pyd would create conflicts with emme 4.6 installation. As a workaround just delete this file.


### Step 10: Test
Open anaconda powershell prompt window.  Run the following command lines.  
_Attention: Anaconda may automatically create a shortcut to the BKRCast virtual environment. Do not use it. It may or may not work. Always start from Anaconda prompt window._  
`conda activate BKRCast`  
`python`  
`import inro.emme.desktop.app`  
`import inro.modeller`  
`import geopandas`  
`import fiona`  
If no error message appears, the Emme packages have been successfully installed in anaconda.  

**Errors Related to "module os has no attribute 'add_dll_directory'"**  
You might encounter an error similar to the following:  
![image](https://github.com/user-attachments/assets/ce1f4ea6-50d8-425b-8aaa-95acdda036c1)  
The error is most likely caused by incompatibility with fiona. The compatible version is 1.8.5. To verify, run the following command in BKRCast virtual environment.  
`conda list fiona`  

If fiona is version 1.9.6 or newer, it confirms the incompatibility. To resolve this issue, follow these steps:  
`pip uninstall fiona`  
`pip install fiona==1.8.5`

If you see messages like the ones in this screenshot, it means fiona 1.8.5 is already installed somewhere (likely as part of EMME installation). In this case, you can skip the fiona installation step. 
![image](https://github.com/user-attachments/assets/1c75f5fd-ea07-4d04-9393-7f7e2654db51)

Now you can test it in BKRCast virtual environment again.  
`python`
`import fiona`

**Errors Related to 'Some dll is not loaded'**  
If you encounter an error message saying **some dll is not loaded**, first make sure the environmental variables are configured correctly (e.g., _%EMMEPATH%\programs;%EMMEPATH%\Python37\modeller_ are included in PYTHONPATH, not in PATH). If the error still exists, try this additional step below:

* Create a text file named `set_path_for_BKRCast.bat` in the root directory of D drive. 
* Add the following two lines to this batch file.  
`set EMMEPATH=C:\Program Files\INRO\Emme\Emme 4\Emme-4.6.0`  
`set PATH=%EMMEPATH%\programs;%EMMEPATH%\Python37\modeller;%PATH%`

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
