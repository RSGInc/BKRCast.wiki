BKRCast creates EMME databanks for different time period from scratch through Python code. It creates EMME databanks, EMME project folders, and then constructs EMME models by importing networks and attributes into databanks. Basic extra attributes including traffic counts are also imported.  

Network files including but not limited to attributes, functions and traffic counts, need to be created as part of network input files. Together with other files, they form BKRInputs to feed into BKRCast. All input files are saved in [`base_inputs`](https://github.com/bellevuewa/BKRCast/blob/63c1557c54985253f58144d72c08003c385c417e/input_configuration.py#L22) folder.  

To keep network consistent between different horizon years and scenarios, we decide to manage the auto, transit and non-motorized network in one EMME database named network master database. All future projects (with different opening year) are coded in one scenario. Project attributes are recorded as current values (prefix @exist_) and improved values (prefix @imp_). A EMME modeler tool named [Populate Network](https://github.com/bellevuewa/BKRCast_Tools/blob/master/PopulateNetworkV2.py) is used to generate networks input files and attributes for four different time periods. **That means if we need to modify model network, we always go to this master database for modification. Then run the utility tool to populate a new set of network files.** 

# Network Master Database

Currently the future projects including CIP and TFP projects have been incorporated into the master network database. Several link extra attributes are used to store the existing conditions and the future improvements. The following table lists those attributes.

Data|Existing Attribute|Improvement Attribute
--|--|--|
lanes|`@exist_lanes`|`@imp_lanes`
lane capacity(ul1)|`@exist_lanecap`|`@imp_lanecap`
vdf|`@exist_vdf`|`@imp_vdf`
speed (ul2)|`@exist_speed`|`@imp_speed`
`@tolllane`|`@exist_hot`|`@imp_hot` 
[`@biketype`](https://github.com/bellevuewa/BKRCast/wiki/Non-motorized-Model#biketype)|`@exist_biketype`|`@imp_biketype`

Other relevant attributes are listed below.  

Attribute | Description
----------|------------
`@bike_year` | bike facility project year (for non-motorized only)
`@project_label` | project label
`@project_year`  | project year (for auto mode only)

@tolllane/@exist_hot/@imp_hot values:  
1:I405 north section, leaving Bel  
2: I405 north section, going Bel  
3: I405 south section, leaving Bel  
4: I405 south section, going Bel  
5: HOV  
6: HOV2+ free (for SR167) 

The existing condition refers to Year 2014. When a future project becomes available, it should be coded in the master database with the attributes listed above.  

VDF cannot be zero. Therefore, if a link is created for a future year, its @exist_vdf value should be set to 24. The function of vdf 24 makes sure the travel time is high enough so that no trip would be assigned on those links. 

Slight difference does exist in auto network between each time period, due to I-5 reversible lanes. @revlane is used to flag reversible lanes, where 1 is for northbound and 2 is for southbound.  

Link shape should be coded as well.  

File  | Description| Inputs Folder
------|------------|------------ 
am_transit.in | AM transit network | `[base_inputs]/networks`
md_transit.in | MD transit network | `[base_inputs]/networks`
pm_transit.in | PM transit network | `[base_inputs]/networks`
ni_transit.in | NI transit network | `[base_inputs]/networks`
am_roadway.in | AM roadway network | `[base_inputs]/networks`
md_roadway.in | MD roadway network | `[base_inputs]/networks`
pm_roadway.in | PM roadway network | `[base_inputs]/networks`
ni_roadway.in | NI roadway network | `[base_inputs]/networks`
am_linkshapes.in | shape file for AM roadway network | `[base_inputs]/networks`
md_linkshapes.in | shape file for MD roadway network | `[base_inputs]/networks`
pm_linkshapes.in | shape file for PM roadway network | `[base_inputs]/networks`
ni_linkshapes.in | shape file for NI roadway network | `[base_inputs]/networks`
am_turns.in | AM turn penalty file | `[base_inputs]/networks`
md_turns.in | MD turn penalty file | `[base_inputs]/networks`
pm_turns.in | PM turn penalty file | `[base_inputs]/networks`
ni_turns.in | NI turn penalty file | `[base_inputs]/networks`
[sc_headways.csv](https://github.com/bellevuewa/BKRCast/wiki/File-Format#sc_headwayscsv) | transit headway file (including headways for four time periods) | `[base_inputs]/networks`
[transit_stops.csv](https://github.com/bellevuewa/BKRCast/wiki/File-Formats#transit_stopscsv) | stops locations for transit submodes bus, ferry, commuter_rail, light_rail, and express | `[base_inputs]/networks`
vdfs6to9.txt | VDF file for AM | `[base_inputs]/vdfs`
vdfs9to1530.txt | VDF file for MD | `[base_inputs]/vdfs`
vdfs1530to1830.txt | VDF file for PM | `[base_inputs]/vdfs`
vdfs1830to6.txt | VDF file for NI | `[base_inputs]/vdfs`
vehicles.txt | vehicle definition file | `[base_inputs]/networks`

The network input files should be copied to [base_inputs].  
Attributes can be exported by another utility [Export Attributes](https://github.com/bellevuewa/BKRCast_Tools/blob/master/ExportAllAttributes.py). The attribute list is [here](https://github.com/bellevuewa/BKRCast/wiki/Extra-Attributes).  

Exceptions:  
1. As of EMME 4.3.5, outputs from function export tool cannot be imported back by import tool. INRO is aware of this problem and a fix is coming in the upcoming update. Before the fix, EMME console mode should be used to export functions.  

## Transit Line Coding
Similar approach is used in transit line coding to include all future transit lines. The relevant attributes are listed below.  

Attribute | Description
----------|------------
ut1 | AM headway
ut2 | MD headway
ut3 | PM headway
@nihdwy | NI headway
@tstart | start year
@tend | end year


@tactive is only used for flagging transit lines that would be active in horizon year when network is populated, and **there is no need to manually update its values**.   

# Key points in master database update  
## Node
When creating a new node, need to make sure the following attributes are correct:  
`@bkrnode`

## Links
When creating a new auto link, need to make sure the following attributes **shouldn't** be zeros, or have blanks or default values):  
`@exist_vdf`, `@imp_vdf`, `length`, `mode`, `type`, `@class`      
`@exist_lanes`, `@imp_vdf`
`@exist_speed`, `@imp_speed`  
`@exist_lanecap`, `@imp_lanecap`  
`@exist_biketype`, `@imp_biketype`  
 

the following attributes, in general, **should be zeros**, unless we have counts on that specific link:  
`@slid`, `@slcnt_pm_2014`, `@slcnt_am_2014`, `@slcnt_pm_2018`, `@slcnt_am_2018`  
`@local_cnts_pm_2014`, `@local_cnts_am_2014`, `@local_cnts_pm_2014`, `@local_cnts_am_2018`  
`@slcnt_md_2014`, `@local_cnts_md_2014`  
`@kirkland_slid`  
`@red_tube_cnt_tag`, `@red_tubecnt_am_2018`, `@red_tubecnt_pm_2018`  
`@revlane`, `@revlane_cap`  
`@rdly`    


values of the following attributes are dependent on locations:  
`@bkrlink`, `@subarea`, `@belcbd`, `@exist_hot`, `@imp_hot`        

