# Auto Traffic
## Link Extra Attributes

Field   Name | Description | Vehicle   Classification
-- | -- | --
@svtl1 | SOV toll income level 1 | passenger car
@svtl2 | SOV toll income level 2 | passenger car
@svtl3 | SOV toll income level 3 | passenger car
@svnt1 | SOV no toll income level 1 | passenger car
@svnt2 | SOV no toll income level 2 | passenger car
@svnt3 | SOV no toll income level 3 | passenger car
@h2tl1 | HOV2 toll income level 1 | passenger car
@h2tl2 | HOV2 toll income level 2 | passenger car
@h2tl3 | HOV2 toll income level 3 | passenger car
@h2nt1 | HOV2 no toll income level 1 | passenger car
@h2nt2 | HOV2 no toll income level 2 | passenger car
@h2nt3 | HOV2 no toll income level 3 | passenger car
@h3tl1 | HOV3+ toll income level 1 | passenger car
@h3tl2 | HOV3+ toll income level 2 | passenger car
@h3tl3 | HOV3+ toll income level 3 | passenger car
@h3nt1 | HOV3+ no toll income level 1 | passenger car
@h3nt2 | HOV3+ no toll income level 2 | passenger car
@h3nt3 | HOV3+ no toll income level 3 | passenger car
@lttrk | light truck volume (obsolete) (| light truck (obsolete)
@mveh | medium truck volume | medium truck
@hveh | heavy truck volume | heavy truck
@tveh | total vehicle volume | all vehicles
@metrk | medium truck in PCE | medium truck
@hvtrk | heavy truck in PCE | heavy truck
@trnv3 | bus in PCE | heavy truck
@bveh  | bus volume | heavy truck
@bvol | bike volume | bike

### Total Vehicle Volume
`@tveh = @svtl1 + @svtl2 + @svtl3 + @svnt1 + @svnt2 + @svnt3 + @h2tl1 + @h2tl2 + @h2tl3 + @h2nt1 + @h2nt2 + @h2nt3 + @h3tl1
                                    + @h3tl2 + @h3tl3 + @h3nt1 + @h3nt2 + @h3nt3 + @lttrk + @mveh + @hveh + @bveh`  
# Transit 
## Transit Activity at Stop
attribute name in TOD | description  
----|--------------------------
`@tboard_nde`|total boarding at stop 
`@tiboard_nde`|initial boarding at stop 
`@trsboard_nde`| transfer boarding at stop
`@talight_nde`| total alighting at stop  
`@finalight_nde`| final alighting at stop
`@trsalight_nde`| transfer alighting at stop

## Transit Activity on Segment
attribute name in TOD | description | expression
----|--------------------------|-----
`voltr` | transit volume on segment
`thrupass` | transit through passengers at i-node | `thrupass = voltr - board`
`board` | total boarding at i-node | 
`algiht` | total alighting at i-node | `alight = Pprev->voltr - voltr + board`
`@tboard`|total boarding at i-node | `@tboard = board`
`@iboard`|initial boarding at i-node
`@trsboard`|transfer boarding at i-node | `@trsboard = @tboard - @iboard`
`@talight`|total alighting at i-node | `@talight = alight`  
`@finalight`|final alighting at i-node
`@trsalight`|transfer alighting at i-node | `@trsalight = @talight - @finalight`

  


## Bus Volume
`@bveh = @trnv3 / 2.0`  

# Truck Volume
`@mveh = @metrk / 1.5`  
`@hveh = @hvtrk / 2.0`  

# Bike
`@bvol` 
