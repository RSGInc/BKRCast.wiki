RSG, Inc developed paid ride share mode (TNC mode) for the city in 2020. Click [here](https://github.com/bellevuewa/BKRCast/files/12286046/BKRCast.Model.Paid.Ride.Share.Integration.Memo.docx) to view the tech memo.  

To understand the technical details in daysim regarding the AV and TNC mode, please read [Changes to handle AVs and paid ride share mode](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Fwiki%2FRSGInc%2FDaySim%2Fdocs%2FDocumentation%2520of%2520DaySim%2520changes%2520to%2520handle%2520AVs%2520and%2520paid%2520ride%2520share%2520mode.docx&wdOrigin=BROWSELINK).  

To activate this mode, in [`input_configuration.py`](https://github.com/bellevuewa/BKRCast/blob/develop/input_configuration.py), set   
`include_tnc == True`  

**Trip tables with TNC mode are saved in additional matrices. Then TNC trip tables are merged into auto mode before assignment. Therefore, trip tables for auto mode include TNC mode.**






