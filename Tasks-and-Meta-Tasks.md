# Tasks and Meta Tasks
`Revised 19 Nov 2018`

## Performing Tasks
Each settler is given a list of Tasks within the scope of his Role Type and his Job Type. 

Users may take a look at the Preference tab in the Person Window of each settler to discover his/her task preferences.

While a settler normally undertakes one task at a time, some tasks requires a person to walk to a specific area of a building/settlement and thus executing sub-tasks (such as `WalkOutside`, `ExitAirlock`, `WalkRoverInterior`, etc).

Initially most settlers will spend much of their time performing Tasks that have to do survival by living off the land. They may be busy in maintenance, ensuring life support resources are well balanced, growing crops in greenhouses, and manufacturing needed parts and equipment in workshops. 

A settler may be chosen to participate in a Mission. During a mission, he/she will perform specific functions that are unique to that mission.  

Gradually, settlers will begin to go out on rover missions to gather resources, prospect and mine minerals, and trade with neighboring settlements via trading missions, and explore/study surrounding landscapes.

## Meta Tasks
There is a total of 40+ Meta Tasks or Tasks in mars-sim. 

Each Meta Task class usually has a corresponding Task class. 

Meta Task is a class that set up preconditions and filters for calculating the probability or likelihood of selecting the corresponding Task.

Meta Tasks or Tasks are divided into 3 categories based upon the hour of `Work Shift` that he/she has.

| Categories of Tasks |
| --- |
| Work Hour Tasks |
| Non-work Hour Tasks |
| Any Hour Tasks |

> Note: that they are non-overlapping.

## Work Shift
During the duty hours of one's `Work Shift`, one will perform only `Work Hour Tasks` and `Any Hour Tasks`. 

During the off duty, one will perform only `Non-work Hour Tasks` and `Any Hour Tasks`.

For a small settlement, each sol is divided into Work Shift `A` and `B`.

For more developed settlement, each sol is divided into Work Shift `X`, `Y` and `Z`.

If a person signs up for a mission, he will be put into the `On-Call` work Shift.

