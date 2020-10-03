# Maintenance

`Revised : 02 Oct 2020`

The concept of Maintenance involves both the *Wear and Tear* and *Repair Work* modeling on the following 4 types of units : 
 
| Unit |
| --- |
| Equipment|
| Vehicle|
| EVA suit|
| Building|

Currently, the [MalfunctionManager](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/malfunction/MalfunctionManager.java) class handles the onset of malfunctions as well as the maintenance monitoring.

### Wear
First of all, the wear from use over time plays into how likely an equipment may [malfunction](https://github.com/mars-sim/mars-sim/wiki/Malfunctions). 

### Active vs. Passive Use
The simulation would track the amount of *active use time* for equipment, vehicles, and buildings and determines the amount of maintenance needed.
 
### Building Maintenance
As settlers perform the task of `Maintenance` and/or `MaintenanceEVA` on a building, the health condition of that building will be restored. 

### Vehicle Maintenance
For vehicles, settlers may similarly perform the task of `MaintainGroundVehicle` or `MaintainGroundVehicleGarage` on a vehicle to improve/restore its health condition.

### Parts 
When an unit is due for a maintenance task, certain *parts* will be needed to retrofit. If these parts run out in a settlement, players may manually replenish them or wait for the next resupply mission. 

### Economics
When there is an added demand on those parts, it will drive up their Value Points and the settlement will likely manufacture them in workshops or to trade them in from other nearby settlements.

### Future Work
In future, it makes sense for settlers to salvage an equipment for parts when that equipment may be too worn out to be of much value.

We will probably need to model a new algorithm for salvaging parts to go beyond how *Wear and Tear* is currently implemented. 

Imagine that settlers have been using a lot of worn-out equipment, vehicles, or buildings when they could have recovered their materials and build new ones.