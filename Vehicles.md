## Vehicles
`Revised : 01 Dec 2018`

### Vehicle Type

As of v3.1.0, we have the following vehicles available for missions:

| Type of Vehicles |
| --- |
| Explorer Rover |
| Transport Rover |
| Cargo Rover |
| Light Utility Vehicle |

* Explorer Rover - A rover for collecting rock samples from remote sites and ice prospecting.

* Transport Rover - A rover for transporting people from one settlement to another.

* Cargo Rover - A rover for transporting cargo from one settlement to another. It helps out during emergency supply mission and as well as trading mission.

> Note 1 : the first 3 types of vehicles above may also be called called `Rover` throughout the simulation. A `Rover` is a pressurized vehicle, suitable for long distance traveled. It may be furnished with a sick bay, a lab, etc. Each `Rover` is given a specific name (such as `Deimos Tide`, `Red Mariner`, `Shooting Star`) randomly selected from vehicles.xml.

* Light Utility Vehicle (LUV)- A small, un-pressurized, one-crew utility vehicle with attachable parts. It is for construction of new site and buildings as well as performing mineral and drilling operation. 

> Note 2 : for LUVs, they will be named `LUV 001`, `LUV 002`, `LUV 003`, etc.

### Tools (Attachment for LUV)

| Tools | Description |
| --- | --- |
| Pneumatic Drill | A pneumatic hand for lifting |
| Bulldozer blade |  A bulldozer blade (possible use for new structures) | 
| Backhoe |  An excavating equipment with a digging bucket on the end of a two-part articulated arm |  
| Soil Compactor | A drum roller that applied stress to a soil | 
| Drilling Rig | A motor platform for supporting drilling (used in conjunction with the crane boom) | 
| Crane Boom | A long, telescopic or fixed arm for moving objects | 

### Range

The range [in km] of a vehicle depends on various factors. 

While the `base range` of a vehicle is calculated at the beginning of the simulation and is a fixed number, the `instantaneous range` of a vehicle, on the other hand, depends on the amount of payload at the moment of your query and is thus an estimate of how far the vehicle can still travel. 

To find the base range of a vehicle, we need to know the total amount of energy [in kWh] out of a full tank of methane.

For a typical BEV, the [capacity](https://www.autoblog.com/2009/11/19/greenlings-whats-the-difference-between-kw-and-kwh/) of the electrical battery is in `kWh`.

In our case, we use `Solid Oxide Fuel Cell (SOFC)` because `methane` is readily available from `Sabatier Reactor`.

So for our rovers on Mars, we need to know the `Specific Energy` of methane, which is 15.416 [kWh/kg] or 55.5 [MJ/kg] as well as the capacity of the fuel tank [in kg] 

> Note : 3.6 MJ = 1 kWh

We obtain the total energy on a full tank of methane as follows : 

```
Total energy [kWh] =  METHANE_SPECIFIC_ENERGY [kWh/kg] * Fuel Capacity [kg] * SOFC_CONVERSION_EFFICIENCY
```

> Note 2 : SOFC_CONVERSION_EFFICIENCY = 0.57

Thus, the base range of the vehicle is as follows : 
```
Base Range [km] = Total Energy[kWh]  / Drivetrain Efficiency [kWh/km] ;
```