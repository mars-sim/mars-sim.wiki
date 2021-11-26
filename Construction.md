## Construction
`Revised 25 Nov 2021` 

### Two Approaches
There are two ways of adding a building in mars-sim, namely, via *Resupply Tool* or *Mission Tool*.

The easiest way is using the *Resupply Tool*. Players may choose the types of the building and allocate resources to be shipped to an existing settlement or start a brand new settlement.  

Using the *Mission Tool* is more challenging. Players may start a new *Construction Mission*. First one must choose the type of **foundation** to build upon and go from there.

> Note that in order to complete a construction mission, the player must have to plan ahead to make sure the settlement has enough resources to spare or else the construction mission will halt halfway and unable to finish what it has started.

### Construction Mission
The first step is to lay a foundation. There is a total of 9 types of foundations and 2 types of sites available. 

Once the foundation/site is done, player will need to construct a **Frame** on top of it. 

Once the frame is done, player may construct a **Building** on top of the frame.

The type of foundation a player lays dictates what frame can be built. Based on that frame, a particular type of building can be erected. 

The construction tree below shows the tree hierarchy of the type of foundation/site, the frame and the building that can be constructed. 

> Note that the required quantity or amount of resources, parts and equipment are in brackets and may have change.

### 12 Construction Trees : 

#### 1. Surface foundation 3m x 2m 
```
Surface foundation 3m x 2m
 └── Brick bin frame
       ├── Concrete storage bin 
       ├── Cement storage bin 
       ├── Mortar storage bin 
       ├── Lime storage bin
       ├── Carbon storage bin 
       ├── Regolith storage bin 
       ├── Sand storage bin
       ├── Ice storage bin
```

#### 2. Surface foundation 5m x 5m
```
Surface foundation 5m x 5m
 ├── Steel frame tower
 |     └── Wind turbine
 └── Small steel frame
       ├── Methane power generator
       └── Small sabatier processor
```

#### 3. Surface foundation 10m x 5m
```
Surface foundation 10m x 5m
 └── Array frame
       ├── Solar photovoltaic array
       ├── Solar thermal array
       └── Small battery array
```

#### 4. Surface foundation 9m x 9m
```
Surface foundation 9m x 9m
 └── Round hab frame
       ├── Lander hab
       ├── Storage hab
       ├── Research hab
       ├── Residential hab
       ├── Medical hab
       └── Machinery hab
```

#### 5. Subsurface foundation 5m x 5m x 3m
```
Subsurface foundation 5m x 5m x 3m
 └── Small brick shed frame
       ├── Manufacturing shed
       ├── Bunkhouse
       ├── Storage shed
       └── Mining lab
```

#### 6. Subsurface foundation 5m x 10m x 3m
```
Subsurface foundation 5m x 10m x 3m
 └── Vaulted glass brick frame
       └── Inground greenhouse
```

#### 7. Subsurface foundation 10m x 10m x 3m
```
Subsurface foundation 10m x 10m x 3m
 └── Small vaulted brick frame
        └── Outpost hub
```

#### 8. Ramped subsurface foundation 15m x 18m x 5m
```
Ramped subsurface foundation 15m x 18m x 5m
 └── Garage brick frame
        └── Loading dock garage
```

#### 9. Shallow borehole drilling site 5m x 10m
```
Shallow borehole drilling site
 └── Small areothermal well frame
        └── Small areothermal well
```

#### 10. Deep borehole drilling site 10m x 15m
```
Deep borehole drilling site
 └── Large areothermal well frame
        └── Large areothermal well
```

#### 11. Surface foundation variable size
```
Surface foundation variable size
 └── Hallway frame
        └── Hallway
```

#### 12. Subsurface foundation variable size
```
Subsurface foundation variable size
 └── Brick tunnel frame
        └── Tunnel
```

#### 13. Lander hab (refit) -- **FEATURE FOR FUTURE** ---
```
Lander hab (refit)
 ├── Storage hab
 ├── Research hab
 ├── Residential hab
 ├── Medical hab
 └── Machinery hab
```	