Here is list of some common problems faced by users:
* [Import Error: No module named inro.emme.desktop.app](https://github.com/RSGInc/BKRCast/wiki/Troubleshooting#import-error-no-module-named-inroemmedesktopapp)
* [Debugging problem using Visual Studio 2017](https://github.com/bellevuewa/BKRCast/wiki/Troubleshooting#debugging-problem-using-visual-studio-2017)

## Import Error: No module named inro.emme.desktop.app
An incomplete Python setup is often the cause of this error. See python setup instructions [here](https://github.com/RSGInc/BKRCast/wiki/BKRCast%20Setup#anaconda-python). 

Confirming the following should eliminate the import error:
 
* Delete 'ply' folder under Anaconda Python install 
* Include `inro.pth` file under Anaconda Python install `Anaconda2\Lib\site-packages`
* Confirm that Anaconda paths (`c:\Anaconda2;c:\Ananconda2\Scripts;c:\Anaconda2\Library\bin`) are at the beginning of PATH system variable string in Windows environment

## Debugging problem using Visual Studio 2017
When using Visual Studio 2017 as IDE to debug BKRCast code, you probably will get trapped in an unexpected exception, similar like this ![Debug_Error](images/TS_Debug_Error.png). If you run this code, you will never get any issue. But if you debug it, it will get trapped in the highlighted EMME API. 

The solution is to disable `Enable Just My Code` in VS Debug setting.
![Solution_debug_error](images/TS_Enable_Just_my_code.png)