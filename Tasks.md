# Tasks
`Revised 26 Dec 2018`

## Performing Tasks
Each settler is given a list of Tasks within the scope of his Role Type and his Job Type. 

Users may take a look at the Preference tab in the Person Window of each settler to discover his/her task preferences.

While a settler normally undertakes one task at a time, some tasks requires a person to walk to a specific area of a building/settlement and thus executing sub-tasks (such as `WalkOutside`, `ExitAirlock`, `WalkRoverInterior`, etc).

Initially most settlers will spend much of their time performing Tasks that have to do survival by living off the land. They may be busy in maintenance, ensuring life support resources are well balanced, growing crops in greenhouses, and manufacturing needed parts and equipment in workshops. 

A settler may be chosen to participate in a Mission. During a mission, he/she will perform specific functions that are unique to that mission.  

Gradually, settlers will begin to go out on rover missions to gather resources, prospect and mine minerals, and trade with neighboring settlements via trading missions, and explore/study surrounding landscapes.

## Meta Tasks
There is a total of 40+ Meta Tasks or Tasks in mars-sim. 

A Meta Task is simply a class that set up preconditions and filters when calculating the probability or likelihood of selecting its corresponding Task.

Each Meta Task class usually has a corresponding Task class. 

For instance, the Meta Task `SleepMeta` corresponds with the Task `Sleep`. 

Meta Tasks or Tasks are divided into 3 categories which corresponds to the [Work Shift](https://github.com/mars-sim/mars-sim/wiki/Work-Shift) of a person.

| Categories of Tasks |
| --- |
| Work Hour Tasks |
| Non-work Hour Tasks |
| Any Hour Tasks |

> Note: that they are non-overlapping.


