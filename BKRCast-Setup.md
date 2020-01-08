This section contains two subsections that describe the BKRCast model setup process:
- [System Setup](https://github.com/RSGInc/BKRCast/wiki/BKRCast%20Setup#system-setup)
- [Model Setup](https://github.com/RSGInc/BKRCast/wiki/BKRCast%20Setup#model-setup)

## System Setup

The following steps are recommended to prepare a machine for a BKRCast model run:

### Anaconda Installation
* Download Anaconda [here](https://repo.continuum.io/archive/)
* Select the 64-bit version with Python 2.7 `Anaconda2-5.0.1-Windows-x86_64.exe`
* Install Microsoft Visual C++ 9.0 from http://aka.ms/vcpython27.
* It is highly recommended to install Anaconda virtual environment on your computer. Follow steps below to install the BKRCast virtual environment.
* Download the configuration file [here](Documents/bkrcast.yml)
* Under Anaconda prompt console, change directory to the folder where you just downloaded the configuration file. Run the following command to build a virtual environment called "BKRCast" for running BKRCast:  
  `conda env create -f bkrcast.yml`    
    
If you need to install pandana, follow the steps below (Your do not need it if you have successfully installed BKRCast virtual environment).
* Open an Anaconda prompt window and install Pandana.   
  `conda config --add channels udst`(udst could be already added as a anaconda channel)  
  `conda install pandana`  (if pandana was not found, try `conda config --add channels conda-forge` first and then do conda install again)  
  In prompt window, type 'python' to start a python session. Type `import pandana as pdna`. If you see any import error, these errors need to be addressed before move on.  

  
_The PATH variable change (below) is not required on the latest Windows platform_
* Update PATH in your system variables:
   * Open the Windows environment variables menu
   * Locate the PATH system variable, and select the "edit" button 
   * Move all Anaconda-related paths (often found at the end) to the beginning. If you do not see any anaconda related paths, manually add the following entries at the very beginning, separated by ';':  
     `C:\Anaconda2;C:\Anaconda2\Scripts;C:\Anaconda2\Library\bin;C:\Anaconda2\Lib;C:\Anaconda2\Lib\site-packages;`
   * Click "Save"


### Anaconda Python
* Locate the target Python install folder using Windows File Explorer and delete the folder "ply" under `Ananconda2\Lib\site-packages`
* **(for EMME 4.2.9 only)** Copy the file `[Emme Path]\Python27\Lib\site-packages\Inro.pth` to Anaconda python install : `Anaconda2\env\BKRCast\Lib\site-packages`  
* **(for EMME 4.4+ only)** Copy the file `[Emme Path]\emme.pth` to Anaconda python install : `Anaconda2\env\BKRCast\Lib\site-packages`

Emme's Python libraries can conflict with the Anaconda install used to run Python. As of Emme release 4.2.3, there is a known conflict with the Anaconda libraries. The "ply" library from Anaconda clashes with Emme. INRO's solution is to remove this library from the Anaconda install and rely on the Emme version instead. This can be done from the command prompt with `conda uninstall ply`. Emme looks to its local install of these packages when the "ply" library is removed from Anaconda, which should eliminate the known conflict.

### Emme
* Open Emme Desktop
* Go to Tools → Application Options → Modeller

![Setup EMME](images/setup_emme.png)

* Change "Python path" to point to the target Anaconda install folder and click “OK”
* Close Emme

### GitHub Installation
* Download and install GitHub Desktop from [here](https://desktop.github.com/) 
* Download and install Git LFS from [here](https://git-lfs.github.com/) 
* Start Git LFS by entering `git lfs install` in a command line window
![Start Git LFS](images/start_git_lfs.png)

### Git Installation
Download Git from https://git-scm.com/download/win. Choose latest 64-bit Windows version. Follow the installation instructions to complete installation. 

### Git Credential Manager
It is recommended to download and install [git credential manager for Windows](https://github.com/Microsoft/Git-Credential-Manager-for-Windows/releases/tag/v1.16.1).

### TortoiseGit Installation
Download TortoiseGit from https://tortoisegit.org/download/. Choose latest 64-bit version. Follow the installation instruction to complete installation. 

## Model Setup

The following steps are recommended to set up the BKRCast model on a machine:

1. Download setup:
  * Open Anaconda prompt window (console mode). Change current directory to the working directory.
  * Run command `git clone https://github.com/bellevuewa/BKRCast`. This command is to clone the [BKRCast repository](https://github.com/bellevuewa/BKRCast). This is a public repository and primarily contains scripts/programs and configuration files.   
    [Daysim](https://github.com/RSGInc/DaySim/wiki) is installed in daysim_2016 subfolder. The current Daysim version BKRCast is using is 2.2.0-beta.427.
  * Run command `git clone https://github.com/RSGInc/BKRCastInputs`. This command is to clone the [BKRCast inputs repository](https://github.com/RSGInc/BKRCastInputs). Due to its large file size this repository may take longer to download. This is a private repository that contains model input files. 
  * Move files under BKRCastInputs to BKRCast/inputs.

2. Update [input_configuration.py](https://github.com/bellevuewa/BKRCast/blob/master/input_configuration.py):
  * Under BKRCast root folder, open input_configuration.py in a text editor.
  * Set `project_folder` to the BKRCast folder on the target machine
  * Set `parcels_file_folder` to the directory of the primary parcel file

  ![Update input_configuration.py](images/update_input_config.png)

The following tree diagram represents a BKRCast model directory that is ready for a model run based on the aforementioned setup guidance.

![BKRCast Model Directory](images/bkrcast_directory_tree.png)