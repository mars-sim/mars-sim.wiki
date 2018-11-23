# Wear and Tear

`Revised : 23 Nov 2018`

This development idea involves refining the concept of `Wear and Tear` on equipment, vehicles, and buildings, etc. 

First of all, wear from use over time plays into how likely an equipment may [malfunction](https://github.com/mars-sim/mars-sim/wiki/Malfunctions-and-Field-Reliability). 

As of 3.1.0-b2, the simulation currently tracks the amount of active use time for equipment, vehicles, and buildings between maintenance.
 
As settlers perform the Task of `Maintenance` and/or `MaintenanceEVA` on a building, the health condition of that building will improve. 

For vehicles, settlers may perform `MaintainGroundVehicle` and/or `MaintainGroundVehiclGarage` on a vehicle, the health condition of that vehicle will be restored. 

There are times when new `Parts` are due for maintenance task. If these `Parts` run out in a settlement since the last resupply mission, it would drive the settlement to manufacture them in workshop or to trade them in from other nearby settlements.

In future, it makes sense for settlers to salvage an equipment for parts simply because it is too worn out to be of much value.

We will probably need to model a new algorithm for salvaging parts to go beyond how `Wear and Tear` is currently implemented. 

Imagine that settlers have been using a lot of worn-out equipment, vehicles, or buildings when they could have recovered their materials and build new ones.

