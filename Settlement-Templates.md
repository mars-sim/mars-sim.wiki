## Settlement Templates

`Revised : 30 Sep 2026`

### A. Intro

A settlement template determines the starting resources of a settlement. 

Each template defines the standard amount or number of resources, parts, equipment, vehicles and buildings that a settlement will have.

A list of xml templates are found in this [directory](https://github.com/mars-sim/mars-sim/tree/master/mars-sim-core/src/main/resources/xml/settlement).

### B. Template Types

There is 8 primary template types from which over 40+ derived settlement templates have been prepared for various countries and agencies :  

| Templates |
| --- |
| Mars Direct Base (Phase 1) |
| Mars Direct Base (Phase 2) |
| Mars Direct Base (Phase 3) |
| Alpha Base (Phase 4) |
| Hub Base |
| Sector Base |
| Trading Outpost |
| Mining Outpost |


### C. Scenarios

At the start of the simulation, users may customize his own scenario using *Simulation Configuration Editor* (SCE). 

SCE aids player to decide on *how many* settlements, *what* type of settlement, *where* they are at, *which* space agency is sponsoring and *how many* people and bots.

Behind the scene, the SCE actually loads up the default values for a particular type of settlement template.
 
*e.g. An Alpha Base typically has 24 people and 12 bots and it comes with 3 Lander Habs, 3 inflatable Greenhouses, 4 MD1 Nuclear Reactor, 2 MD4 Reactor, etc..*

See this [wiki](https://github.com/mars-sim/mars-sim/wiki/Configuring-XML-Files) in explaining the use of other types of XML files.

### D. Future

As we look forward to the future, it makes sense to allow for the launch configuration of a spaceship hurling toward Mars. 

Thus, we surmise that the future of mars-sim would include considering the dry mass of the vehicle, the mass of the fuel and the carrying capacity (the weight of the payload including people, consumables, and equipment on-board) in each arriving/resupply mission between Earth, Moon and Mars. 

We will custom settlement templates to allow players to pursue their own design specifications of a settlement.

Look forward to your contribution of ideas on this topic. 