Network in BKRCast is a combination of Soundcast network and BKR network. Inside BKR area, the network is developed by City of Bellevue with much more details. Outside of BKR area, the network is from Soundcast. The two network were merged together to form the BKRCast network after resolving all consistency and compatibility issues.

# Node
To merge Soundcast nodes (outside of BKR area) and BKR nodes (inside BKR area), we need to uniformly shift the Soundcast node ID number by +10996. The external node ID starts from **15000**. Internal node ID starts from **1550**. Internal BKR nodes are flagged by @bkrnode.  

After merge, minor adjustments were made around the BKR boundary. The following node IDs were changed accordingly.

![BKR boundary nodes](images/BKR_boundary_nodes.PNG)

# Link
Capacity per lane is stored in ul1. Speed is saved in ul2. ul3 is not in use in BKRCast.  

## Type
![link type](images/link_type.PNG)

# Modes
All SoundCast modes are transferred to BKRCast.

# Functions
## VDF
All SoundCast VDF functions are transferred to BKRCast. A few more were added to the BKRCast.  
Below are VDF definitions.  

`fd1  =put((length * 60 / ul2) * (1 + .72 * (1 * (volau + el2) / (ul1 * lanes))^7.2)) + length * (0 .max. (-0.5639 + put(get(1) / length) * (.6398 + get(2) * (-0.0712 + get(2) * (.0004 - .00009 * get(2))))))`  
`fd3  =put((length * 60 / ul2) * (1 + .56 * (1 * (volau + el2) / (ul1 * lanes))^6)) + length * (0 .max. (-0.5639 + put(get(1) / length) * (.6398 + get(2) * (-0.0712 + get(2) * (.0004 - .00009 * get(2))))))`  
`fd5  =(length * 60 / ul2) * (1 + .6 * put(1 * (volau + el2) / (ul1 * lanes))^5.8) + el1 / ((1 - get(1)) .max. .25)`    
`fd7  =(length * 60 / ul2) * (1 + .6 * put(1 * (volau + el2) / (ul1 * lanes))^5.6) + el1 / ((1 - get(1)) .max. .25)`  
`fd9  =(length * 60 / ul2)`  
`fd10 =.01`  
`fd11 =(60 * length / ul2 * (.75 - 3 * put(1 - (volau + volad) / (ul1 * lanes)) + sqrt(9 * get(1) * get(1) + 1.5625))) +((put((volau + volad) / (900 * lanes)) <= .9) * (60 / (900 * lanes - (volau + volad))) + (get(2) > 1.2) * ((((volau + volad) - (900 * lanes)) / 2) * 60 / 900) + (get(2) > .9 .and. get(2) <= 1.2) * ((9 + (get(2) - .9) / (1.2 - .9) * (.1 * 900 * lanes - 9)) * 60 / 900))`  
`fd20 =60 * length / el1`  
`fd24 =99999`  
`fd31 =ul2`  
`fd40 =ul2`  

VDFs are assigned by facility type.  
![vdf assignment](images/vdf_assignment.PNG)  

## TDF
All SoundCast TDF functions are transferred to BKRCast.  
`ft4  =(length * 60 / ul2)`  
`ft5  = ul2`  
`ft6  = 0`  
`ft7  = 11 * length`  
`ft11 = 1.03703 * timau .min. (length * 12)`  
`ft12 = 1.28557 * timau .min. (length * 12)`  
`ft13 =1.26577 * timau .min. (length * 12)`  
`ft14 =1.00584 * timau`  
`ft15 =1.03703 * timau .min. (length * 12)  
`ft16 =1.0928 * timau .min. (length * 12)  

## TPF
Turn penalty functions TPF were added to the BKRCast.  
`fp1  = up1 / 100`  
`fp2  = 0`  
`fp3  = .5 + .15 * (((pvolau + pvolad) * .35 / (300 * up1)) ^ 4)`  
`fp4  = .1 + .15 * (((pvolau + pvolad) * .35 / (300 * up1)) ^ 4)`  
`fp5  = .5 + .15 * (((pvolau + pvolad) * .35 / 1600) ^ 4)`  


# Transit Lines
