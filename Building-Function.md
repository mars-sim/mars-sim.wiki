## Building Function

The idea of a "Building Function" is central to mars-sim.

A building can have one or multiple building functions.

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

Also, some building functions may have sub-functions. 

For instance, RESOURCE_PROCESSING is responsible for liquid/solid/gaseous exchange such as 
* Sabatier, 
* Water Electrolysis, 
* CO2 Reduction, 
* CO2 Pump, 
* Grey Water Recycling, 
* Grey Water Recycling, 
* Carbon Scrubbing, etc..

Functions usually well defined input and output resources. 

For instance, in Carbon Scrubbing process, CO2 is the input resource while O2 is the output resource.

To find out more such as the exchange rate, the power usage requirement, etc. of a resource process, one may look up buildings.xml within the mars-sim-core folder.