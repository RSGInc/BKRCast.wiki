RSG, Inc developed paid ride share mode (TNC mode) for the city in 2020. Click [here](https://github.com/bellevuewa/BKRCast/files/12286046/BKRCast.Model.Paid.Ride.Share.Integration.Memo.docx) to view the tech memo.  

To understand the technical details in daysim regarding the AV and TNC mode, please read [Changes to handle AVs and paid ride share mode](https://github.com/RSGInc/DaySim/wiki/docs/Documentation%20of%20DaySim%20changes%20to%20handle%20AVs%20and%20paid%20ride%20share%20mode.docx).  

To activate this mode, in [`input_configuration.py`](https://github.com/bellevuewa/BKRCast/blob/develop/input_configuration.py), set   
`include_tnc == True`  

**Trip tables with TNC mode will be saved in additional matrices. Then TNC trip tables will be merged into auto mode before assignment. Trip tables for auto mode include TNC mode. ** 


**This new feature is still under testing.**



