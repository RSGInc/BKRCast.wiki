Here is list of some common problems faced by users:
* [Import Error: No module named inro.emme.desktop.app](https://github.com/RSGInc/BKRCast/wiki/Troubleshooting#import-error-no-module-named-inroemmedesktopapp)

## Import Error: No module named inro.emme.desktop.app
This problem generally occurs due to incomplete python setup, see python setup instructions [here](https://github.com/RSGInc/BKRCast/wiki/BKRCast%20Setup#anaconda-python). 

In summary, make sure that:
 
* You have deleted 'ply' folder under Ananconda python install. 
* The file `inro.pth` is present under Anaconda python install `Anaconda2\Lib\site-packages`.
* Anaconda paths (`c:\Anaconda2;c:\Ananconda2\Scripts;c:\Anaconda2\Library\bin`) are at the beginning of path system variable string in your Windows environment.

If issue still persists, contact Nagendra S Dhakar at nagendra.dhakar@rsginc.com for help.