## Building Function

`Revised : 14 Jul 2018`

The idea of a "Function" for a building is central to mars-sim.

A building can have one or multiple functions.

As of v3.1.0, there is a total of 29 available functions :

| Functions |
| --- |
| ADMINISTRATION |
| ASTRONOMICAL_OBSERVATIONS |
| BUILDING_CONNECTION |
| COMMUNICATION |
| COOKING |
| DINING |
| EARTH_RETURN |
| EVA |
| EXERCISE |
| FARMING |
| FIELD_STUDY* |
| FOOD_PRODUCTION |
| GROUND_VEHICLE_MAINTENANCE |
| LIFE_SUPPORT |
| LIVING_ACCOMMODATIONS |
| MANAGEMENT |
| MANUFACTURE |
| MEDICAL_CARE |
| POWER_GENERATION |
| POWER_STORAGE |
| PREPARING_DESSERT |
| RECREATION |
| RESEARCH |
| RESOURCE_PROCESSING |
| ROBOTIC_STATION |
| STORAGE |
| THERMAL_GENERATION |
| THERMAL_STORAGE |
| WASTE_DISPOSAL** |

Note * : NOT implemented yet.

Note **: only partially implemented.

These functions are defined in [FunctionType](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/structure/building/function/FunctionType.java) class and are listed under its attribute tag for each building in [buildings.xml](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/resources/conf/buildings.xml).

The `COOKING` function is implemented under the `cooking` attribute tag as follows :
```xml
 <cooking capacity="2">
    <activity>
      <activity-spot xloc="3.13" yloc="-1.02" />
      <activity-spot xloc="2.8" yloc="-1.35" />
    </activity>
 </cooking>
```

In case of the `RESOURCE_PROCESSING` function that is responsible for gaseous exchange, it comprises the following 4 subsystems or processes functionally modeled : 

| Process Name |
| --- | 
| Sabatier RWGS Reactor | 
| Oxygen Generation System | 
| Grey Water Processor |
| Black Water Processor |

In mars-sim, each resource process has well defined input and output resources. 

In case of the `Oxygen Generation System`, the input resource is H2O while the output resources are H2 and O2, as in a chemical formula.

```xml
 <resource-processing power-down-level=".5">
     <process name="Oxygen Generation System" power-required="3.0" default="on">		`
 	<input resource="water" rate="72" ambient="false" />
 	<output resource="hydrogen" rate="8" ambient="false" />
 	<output resource="oxygen" rate="64" ambient="false" />
     </process>
 </resource-processing>
```

Note that other parameters such as the exchange rate [in kg/sol], the power usage [in kW] requirement, etc. for a resource process are being modeled.

Look for the `resource-processing` attribute tag being used in some buildings (such as `Lander Hab`) in [buildings.xml](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/resources/conf/buildings.xml).

