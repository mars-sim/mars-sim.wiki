# Maintenance

`Revised : 11 Jan 2019`

The concept of Maintenance involves both the *Wear and Tear* and *Repair Work* modeling on equipment, vehicles, and buildings 

First of all, wear from use over time plays into how likely an equipment may [malfunction](https://github.com/mars-sim/mars-sim/wiki/Malfunctions). 

The simulation would track the amount of *active use time* for equipment, vehicles, and buildings and determines the amount of maintenance needed.
 
As settlers perform the Task of `Maintenance` and/or `MaintenanceEVA` on a building, the health condition of that building will be restored. 

For vehicles, settlers may similarly perform the task of `MaintainGroundVehicle` or `MaintainGroundVehicleGarage` on a vehicle to improve/restore its health condition.

When an equipment or a building is due for a maintenance task, certain *parts* will be needed to retrofit. If these parts run out in a settlement, players may manually replenish them or wait for the next resupply mission. 

When there is an added demand on those parts, it will drive up their Value Points and the settlement will likely manufacture them in workshops or to trade them in from other nearby settlements.

In future, it makes sense for settlers to salvage an equipment for parts when that equipment may be too worn out to be of much value.

We will probably need to model a new algorithm for salvaging parts to go beyond how *Wear and Tear* is currently implemented. 

Imagine that settlers have been using a lot of worn-out equipment, vehicles, or buildings when they could have recovered their materials and build new ones.