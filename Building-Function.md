## Building Function

The idea of a "Function" for a building is central to mars-sim.

A building can have one or multiple functions.

As of v3.1.0, there is a total of 28 available functions :
* ADMINISTRATION
* ASTRONOMICAL_OBSERVATIONS
* BUILDING_CONNECTION
* COMMUNICATION
* COOKING
* DINING
* EARTH_RETURN
* EVA
* EXERCISE
* FARMING
* FOOD_PRODUCTION
* GROUND_VEHICLE_MAINTENANCE
* LIFE_SUPPORT
* LIVING_ACCOMMODATIONS
* MANAGEMENT
* MANUFACTURE
* MEDICAL_CARE
* POWER_GENERATION
* POWER_STORAGE
* PREPARING_DESSERT
* RECREATION
* RESEARCH
* RESOURCE_PROCESSING
* ROBOTIC_STATION
* STORAGE
* THERMAL_GENERATION
* THERMAL_STORAGE
* WASTE_DISPOSAL

These functions are defined in `FunctionType` class and are listed under <functions> tag for each building in buildings.xml.

For instance, RESOURCE_PROCESSING is responsible for gaseous exchange such as 
* Sabatier RWGS Reactor, 
* Oxygen Generation System, 
* Grey Water Processor, 
* Black Water Processor, etc..

Each functions has well defined input and output resources. 

In case of the Oxygen Generation System, water is the input resource while H2 and O2 is the output resource.

Note that there are also other parameters such as the exchange rate [in kg/sol], the power usage [in kW] requirement, etc. for a resource process. 