# Construction
`Revised 05 Jul 2019` 

There are two ways of adding a building in mars-sim, namely, via *Resupply Tool* or *Mission Tool*.

Using the *Resupply Tool* is the easiest way. Players can choose the types of the building and allocate resources to be shipped to an existing settlement or a brand new settlement on Mars.  

Using the *Mission Tool* is more challenging. Players may start a new *Construction Mission* and first choose the type of **foundation** to build upon and so on.

Note that, in this case, no doubt, the player will have to plan ahead a bit and will need to make sure the settlement has enough resources to spare or else the construction mission will halt half-way and unable to finish what it has started.

The first step is to lay a foundation. There is a total of 9 types of foundations and 2 types of sites available. 

Once the foundation is done, player will need to construct a **Frame** on top of it. 

Once the frame is done, player may construct a **Building** on top of the frame.

The type of foundation a player lays dictates what frame can be built. Based on that frame, a particular type of building can be erected. 

The construction tree below shows the tree hierarchy of the type of foundation, the frame and the building that can be constructed. Note it also shows the required amount of resources, parts and equipment in brackets.

### 1. Surface foundation 3m x 2m
*  __Surface foundation 3x2__ `[LUV, bulldozer blade, soil compactor]`
    * __Brick bin frame__ `[LUV, crane boom, mortar 1680, water 1680, brick 1680]`
        * __Concrete storage bin__ `[concrete 10]`
        * __Cement storage bin__ `[concrete 10]`
        * __Mortar storage bin__ `[concrete 10]`
        * __Lime storage bin__ `[concrete 10]`
        * __Carbon storage bin__ `[concrete 10]`
        * __Regolith storage bin__ `[concrete 10]`
        * __Sand storage bin__ `[concrete 10]`
        * __Ice storage bin__ `[concrete 10]`

### 2. Surface foundation 5m x 5m
* __Surface foundation 5x5__ `[LUV, bulldozer blade, soil compactor]`
    * __Steel frame tower__ `[LUV, crane boom, concrete 50, water 20, steel truss 20, steel cable 6]`
        * __Wind turbine__ `[LUV, crane boom, wind turbine blade 4, turbine generator 1, power cable 6, electrical wire 20, wire connector 20]`
    * __Small steel frame__ `[LUV, crane boom, concrete 25, water 10, steel truss 10, steel sheet 5]`
        * __Methane power generator__ `[LUV, crane boom, rover generator 1, valve 6, gasket 6, plastic tubing 6, power cable 6, electrical wire 20, wire connector 20]`
        * __Small sabatier processor__ `[LUV, crane boom, valve 6, gasket 6, small electric motor 1, plastic tubing 6, power cable 1, electrical wire 5, wire connector 5]`

### 3. Surface foundation 10m x 5m
* __Surface foundation 10x5__ `[LUV, bulldozer blade, soil compactor]`
    * __Array frame__ `[LUV, crane boom, concrete 50, water 20, steel truss 20]`
        * __Solar photovoltaic array__ `[LUV, crane boom, solar panel 6, power cable 2, electrical wire 20, wire connector 20]`
        * __Solar thermal array__ `[LUV, crane boom, solar parabolic mirror 3, glass tube 6, steel pipe 10, small electric motor 1, turbine generator 1, power cable 2, electrical wire 20, wire connector 20]`
        * __Small battery array__ `[LUV, crane boom, rover battery 10, fiberglass cloth 10, power cable 2, electrical wire 20, wire connector 20]`

### 4. Subsurface foundation 5m x 5m x 3m
* __Subsurface foundation 5x5x3__ `[LUV, bulldozer blade, backhoe, concrete 500, water 200]`
    * __Small brick shed frame__ `[LUV, crane boom, mortar 5926, water 5926, brick 5926]`
        * __Manufacturing shed__ `[LUV, crane boom, cement 20, steel pipe 3, plastic pipe 10, valve 10, gasket 10, plastic tubing 10, power cable 10, electrical wire 50, wire connector 50, epoxy resin bottle 25, small electric motor 1, brick 100]`
        * __Bunkhouse__ `[LUV, crane boom, steel pipe 3, plastic pipe 4, valve 5, gasket 5, plastic tubing 3, power cable 1, electrical wire 10, wire connector 10, epoxy resin bottle 25]`
        * __Storage shed__ `[LUV, crane boom, polyester resin 2, styrene 1, polyethylene 10, steel sheet 10, aluminum sheet 7, plastic sheet 10, fiberglass 5, fiberglass cloth 5, plastic pipe 7, valve 7, electrical wire 7, wire connector 7]`
        * __Mining lab__ `[LUV, crane boom, cement 20, steel pipe 3, plastic pipe 10, valve 10, gasket 10, plastic tubing 10, power cable 10, electrical wire 50, wire connector 50, epoxy resin bottle 25, small electric motor 1, brick 100]`

### 5. Subsurface foundation 5m x 10m x 3m
* __Subsurface foundation 5x10x3__ `[LUV, bulldozer blade, backhoe, concrete 1200, water 400]`
    * __Vaulted glass brick frame__ `[LUV, crane boom, mortar 7000, water 7000, brick 7000, steel truss 4, aluminum sheet 7, glass sheet 10, plastic pipe 7, valve 5, electrical wire 6, wire connector 6, power cable 3, gasket 5, large air duct 2]`
        * __Inground greenhouse__ `[LUV, crane boom, polyester resin 5, styrene 1, polyethylene 10, aluminum sheet 3, plastic sheet 10, fiberglass 5, plastic pipe 5, valve 5, electrical wire 5, wire connector 5]`

### 6. Subsurface foundation 10m x 10m x 3m
* __Subsurface foundation 10x10x3__ `[LUV, bulldozer blade, backhoe, concrete 2500, water 800]`
    * __Small vaulted brick frame__ `[LUV, crane boom, mortar 24000, water 24000, brick 24000]`
        * __Outpost hub__ `[LUV, crane boom, steel pipe 6, plastic pipe 8, valve 10, gasket 10, plastic tubing 6, power cable 2, electrical wire 20, wire connector 20, epoxy resin bottle 50]`

### 7. Ramped subsurface foundation 15m x 18m x 5m
* __Ramped subsurface foundation 15x18x5__ `[LUV, bulldozer blade, backhoe, concrete 2500, water 800]`
    * __Garage brick frame__ `[LUV, crane boom, mortar 40000, water 40000, brick 40000, steel truss 2, steel sheet 5, aluminum sheet 5, plastic pipe 10, valve 5, electrical wire 5, wire connector 5, power cable 2, gasket 4, large air duct 4]`
        * __Loading dock garage__ `[LUV, crane boom, polyester resin 25, styrene 15, polyethylene 50, steel sheet 10, aluminum sheet 10, plastic sheet 10, fiberglass 5, plastic pipe 7, valve 7, electrical wire 5, wire connector 5]`

### 8. Shallow borehole drilling site 5m x 10m
* __Shallow borehole drilling site__ `[LUV, crane boom, drilling rig, water 100, bore drill bit, bore drill pipe 20]`
    * __Small areothermal well frame__ `[LUV, crane boom, concrete 25, water 10, steel truss 10, steel sheet 5]`
        * __Small areothermal well__ `[LUV, crane boom, water 500, condenser coil 1, steel pipe 10, water pump 1, turbine generator 1, valve 5, gasket 5, rover water tank 1, fiberglass cloth 10, power cable 2, electrical wire 20, wire connector 20]`

### 9. Deep borehole drilling site 10m x 15m
* __Deep borehole drilling site__ `[LUV,  crane boom, drilling rig, water 200, bore drill bit 4, bore drill pipe 60]`
    * __Large areothermal well frame__ `[LUV, crane boom, concrete 75, water 30, steel truss 30, steel sheet 15]`
        * __Large areothermal well__ `[LUV, crane boom, water 1500, condenser coil 2, steel pipe 20, water pump 2, turbine generator 2, valve 15, gasket 15, rover water tank 2, fiberglass cloth 20, power cable 2, electrical wire 40, wire connector 40]`

### 10. Surface foundation variable size
* __Surface foundation variable size__ `[LUV, bulldozer blade, soil compactor]`
    * __Hallway frame__ `[concrete 10, water 4, steel post 5]`
        * __Hallway__ `[plastic sheet 2, plastic pipe 3, valve 4, gasket 4, electrical wire 3, wire connector 3]`

### 11. Subsurface foundation variable size
* __Subsurface foundation variable size__ `[LUV, bulldozer blade, backhoe]`
    * __Brick tunnel frame__ `[LUV, crane boom, mortar 2000, water 2000, brick 2000]`
        * __Tunnel__ `[LUV, crane boom, plastic pipe 3, valve 4, gasket 4, electrical wire 3, wire connector 3, epoxy resin bottle 15]`

### 12. Lander hab (refit) -- **FEATURE FOR FUTURE** ---
* __Lander hab (refit)__
    * __Storage hab__
    * __Research hab__
    * __Residential hab__
    * __Medical hab__
    * __Machinery hab__