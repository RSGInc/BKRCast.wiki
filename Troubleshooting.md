Here is list of some common problems faced by users:
* [Import Error: No module named inro.emme.desktop.app](https://github.com/RSGInc/BKRCast/wiki/Troubleshooting#import-error-no-module-named-inroemmedesktopapp)

## Import Error: No module named inro.emme.desktop.app
An incomplete Python setup is often the cause of this error. See python setup instructions [here](https://github.com/RSGInc/BKRCast/wiki/BKRCast%20Setup#anaconda-python). 

Confirming the following should eliminate the import error:
 
* Delete 'ply' folder under Anaconda Python install 
* Include `inro.pth` file under Anaconda Python install `Anaconda2\Lib\site-packages`
* Confirm that Anaconda paths (`c:\Anaconda2;c:\Ananconda2\Scripts;c:\Anaconda2\Library\bin`) are at the beginning of PATH system variable string in Windows environment

If the issue persists, then contact Nagendra S. Dhakar (nagendra.dhakar@rsginc.com) for help.