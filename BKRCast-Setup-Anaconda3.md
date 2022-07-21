
## System Setup
### Step 1: Install EMME4.6 64-bit 
### Step 2: Install Anaconda 3
* Download Anaconda 3 from [Anaconda3-2020.02-Windows-x86_64.exe](https://repo.anaconda.com/archive/Anaconda3-2020.02-Windows-x86_64.exe). 
* Install Anaconda 3. 
### Step 3: create a virtual environment named BKRCast
Open the anaconda powershell prompt console from Start menu. Run the command line:  
`conda create --name BKRCast --clone base`  
### Step 4: Activate the virtual environment by using this command line:  
`conda activate BKRCast`  
If you want to exit the BKRCast virtual environment, run the command line:  
`conda deactivate`

### Step 5: Install pandana package to the newly created BKRCast virtual environment
Run the command line:  
`conda install pandana --channel conda-forge`

### Step 6: Change python path in EMME to the BKRCast virtual environment
* Open EMME Desktop
* Go to Tools → Application Options → Modeller
![Setup EMME](images/setup_emme.png)
* Change **Python Path** to the **BKRCast** environment folder that was created in the steps above. For example, `C:\Users\hdong\Anaconda3\envs\BKRCast`.
* Select Install Package or Update Modeller Package and click OK.
* Go to BKRCast virutal environment `BKRCast\Lib\site-packages`. Verify emme.pth file has been copied to this location. Otherwise, manually copy this file [Emme Path]\emme.pth to `env\BKRCast\Lib\site-packages`.
* Close Emme.

### Step 7: Change Windows system path environment variable.
Right click the `Start` icon and choose `Settings`. To the right column, click `Advanced system settings`, then `Environment Variables`. Double click `Path` under `System variables` section.  Add two paths to the path variable.  
`C:\Users\hdong\Anaconda3\envs\BKRCast\Library\bin`  
`C:\Users\hdong\Anaconda3\envs\BKRCast`  
![system_variable](images/system_variable.PNG)
![path_variable](images/path_variable.PNG)

### Step 8: Delete `sip.pyd` from `env\BKRCast\Lib\site-packages`.
The sip.pyd would create conflicts with emme 4.6 installation. As a workaround just delete this file.

### Step 9: Test
Open anaconda powershell prompt window.  Run the following command lines.  
`conda activate BKRCast`  
`python`  
`import inro.emme.desktop.app`  
If no error message is popped up, it means you have successfully installed emme packages in anaconda.  

Try to open emme modeler. If it opens without any issue, you have successfully set Ananconda BKRCast environmnet.

## Optional software tools 
### Git 
Download Git from https://git-scm.com/download/win. Choose latest 64-bit Windows version. Follow the installation instructions to complete installation. 

### Git Credential Manager
It is recommended to download and install [git credential manager for Windows](https://github.com/Microsoft/Git-Credential-Manager-for-Windows/releases/tag/v1.16.1).

### TortoiseGit 
Download TortoiseGit from https://tortoisegit.org/download/. Choose latest 64-bit version. Follow the installation instruction to complete installation. 

### Notepad++
Notepad++ is a powerful open source text editor. [here](https://notepad-plus-plus.org/downloads/) is the download link.
