## Vehicles
`Revised : 10 Jun 2024`

![Pressurized Cybertruck on Mars](https://github.com/mars-sim/mars-sim.github.io/blob/master/images/Pressurized%20Cybertruck%20on%20Mars.jpg)

### A. Vehicle Types

As of v3.1.0, we have the following 6 types vehicles available for missions:

| Type of Vehicles | Use Case |
| --- | --- |
| Explorer Rover | Collect rock samples from remote sites and ice prospecting |
| Long Range Explorer | A new Explorer Rover variant that has larger fuel capacity to traverse farther|
| Transport Rover | Transport people from one settlement to another |
| Cargo Rover | Transport cargo from one settlement to another. Helps out during Emergency Supply Mission and Trading Mission. |
| Light Utility Vehicle (LUV) | A small un-pressurized  utility vehicle with attachable parts. Operated by a single crew. Constructs new site and buildings. Performs mineral and drilling operation for Mining and Exploration Mission. | 
| Delivery Drone | Transport cargoes of goods from one settlement to another |

> Note 1 : the first 4 types of vehicles above may also be called `Rover` throughout the simulation. 

A `Rover` is a pressurized vehicle, suitable for long distance traveled. It may be furnished with a sick bay, a lab, etc. Each `Rover` is given a specific name (such as `Deimos Tide`, `Red Mariner`, `Shooting Star`) randomly selected from vehicles.xml.

> Note 2 : for LUVs, they will be named `LUV 001`, `LUV 002`, `LUV 003`, etc.

### B. Attachments for LUV

| Tools | Description |
| --- | --- |
| Pneumatic Drill | A pneumatic hand for lifting |
| Bulldozer blade |  A bulldozer blade (possible use for new structures) | 
| Backhoe |  An excavating equipment with a digging bucket on the end of a two-part articulated arm |  
| Soil Compactor | A drum roller that applied stress to a soil | 
| Drilling Rig | A motor platform for supporting drilling (used in conjunction with the crane boom) | 
| Crane Boom | A long, telescopic or fixed arm for moving objects | 

### C. Range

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

### D. Fuel Estimation

Even if you know the estimated distance for your road trip, it's a tricky business in estimating how much fuel is needed for your journey.

Since the *instantaneous* fuel consumption has an unit of *km/kg*. The fuel consumption really depends on how much the vehicle weight at the moment. 

It makes sense that it is only an average figure and it would vary from trip to trip and it's different at the beginning of a trip and at the end of a trip.

In our modeling of a vehicle fuel usage, we need to estimate how much methane gas will be required for a mission trip. 

At the beginning of a trip, resources are plenty. At the end of a trip, most resources should be used up.

We take the estimated fuel consumption as the average of these two extremes.

Given estimated fuel consumption, we can estimate the amount of methane needed for a trip as follows : 

> methane amount [kg] = distance / fuel consumption * margin

Note that the margin figure helps provide extra fuel in case of trip detour.

### E. References

1. SAE Technical Paper on Pressurized Rover Airlocks. 30th International Conference on Environmental Systems Toulouse, France July 10-13, 2000. 
http://www.astrotecture.com/EVA_Systems_files/SAE-2000-01-2389.pdf

2. NASA Space Exploration Vehicle (SEV) Concept.  
https://en.wikipedia.org/wiki/Space_Exploration_Vehicle

3. Planetary Rover Developments Supporting Mars Exploration, Sample Return and Future Human-Robotic Colonization. 
https://www.researchgate.net/publication/225874289_Planetary_Rover_Developments_Supporting_Mars_Exploration_Sample_Return_and_Future_Human-Robotic_Colonization

4. Utilization of Methane as Fuel. 
Specific energy is 55.5	MJ/kg, or 15,416 Wh/kg, or 15.416kWh/kg.
Energy density is 0.0364 MJ/L, 36.4 kJ/L or 10 Wh/L.
Note : 1 MJ = 0.277778 kWh; 1 kWh = 3.6 MJ

5. New small solid oxide fuel cell reaches record efficiency.
As of 2012, Solid Oxide Fuel Cell (SOFC) reached 57% efficiency. 
https://www.sciencedaily.com/releases/2012/05/120531165720.htm

6. Mars Direct: A Simple, Robust, and Cost Effective Architecture for the Space Exploration Initiative.
According to Zubrin, it is estimated that a 1 tonne pressurized ground rover would require about 0.5 kg of
methanol/oxygen bipropellant to travel 1 km. Thus a 800 km round trip excursion would consume about 400 kg of
propellant. 
http://www.marspapers.org/paper/Zubrin_1991.pdf


