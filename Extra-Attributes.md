The following extra attributes will be created as part of input files to feed into BKRCast model.  

Type|Name|Description|Default Value|Inputs Folder
--|--|--|--|----
NODE|@bkrnode|flag for BKR internal nodes|0.0 | `[base_inputs]/extra_attributes`
NODE|@elevation|elevation (from ArcGIS| KC 5ft contour)|0.0| `[base_inputs]/extra_attributes`
LINK|@belcbd|flag for Bellevue CBD|0.0| `[base_inputs]/extra_attributes`
LINK|@biketype|bike lane type for BKR area|0.0| `[base_inputs]/extra_attributes`
LINK|@bkrlink|flag for BKR internal links|1.0| `[base_inputs]/extra_attributes`
LINK|@class|Functional classification|0.0| `[base_inputs]/extra_attributes`
LINK|@local_cnts_am_2014|local counts am 2014|0.0| `[base_inputs]/observed`
LINK|@local_cnts_md_2014|local counts md 2014|0.0| `[base_inputs]/observed`
LINK|@local_cnts_pm_2014|local counts pm 2014|0.0| `[base_inputs]/observed`
LINK|@localcnts_pm_2018|local counts pm 2018|0.0| `[base_inputs]/observed`
LINK|@localcnts_am_2018|local counts am 2018|0.0| `[base_inputs]/observed`
LINK|@localcnts_md_2018|local counts md 2018|0.0| `[base_inputs]/observed`
LINK|@rdly|arterial delay|0.0| `[base_inputs]/networks/rdly`
LINK|@revlane|reversible lane tag|0.0| `[base_inputs]/extra_attributes`
LINK|@revlane_cap|full capacity for reversible lane|0.0| `[base_inputs]/extra_attributes`
LINK|@slcnt_am_2014|Screenline counts 2014 AM peak hour|0.0| `[base_inputs]/observed`
LINK|@slcnt_md_2014|Screenline counts 2014 MD peak hour|0.0| `[base_inputs]/observed`
LINK|@slcnt_pm_2014|Screenline counts 2014 PM peak hour|0.0| `[base_inputs]/observed`
LINK|@slcnt_pm_2018|Screenline counts 2018 PM peak hour|0.0| `[base_inputs]/observed`
LINK|@slcnt_am_2018|Screenline counts 2018 AM peak hour|0.0| `[base_inputs]/observed`
LINK|@slid|Screen line ID|0.0| `[base_inputs]/extra_attributes`
LINK|@slope|splope (calculated in GIS from KC 5ft)|0.0| `[base_inputs]/extra_attributes`
LINK|@subarea|BKR Subarea|-1.0| `[base_inputs]/extra_attributes`
LINK|@Kirkland_slid|Screenlines for Kirkland only|0.0`[base_inputs]/observed`
LINK|@project_year|Project Year|0.0| `[base_inputs]/extra_attributes`
LINK|@project_label|Project Label|0.0| `[base_inputs]/extra_attributes`
LINK|@tolllane|HOV/HOT Status|0.0| `[base_inputs]/extra_attributes`
TRANSIT_LINE|@nihdwy|headway at night|999.0| `[base_inputs]/extra_attributes`
TRANSIT_LINE|@tstart|year the transit line would start service |0| `[base_inputs]/extra_attributes`
TRANSIT_LINE|@tend|year the transit line would end service |0| `[base_inputs]/extra_attributes`
TRANSIT_LINE|@tactive|flag of active transit lines |0| `[base_inputs]/extra_attributes`
LINK|@bike_year|project year for non-motorized only | 0.0| `[base_inputs]/extra_attributes`
LINK|@biketype | bike facility type | 0| `[base_inputs]/extra_attributes`


