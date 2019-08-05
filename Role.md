# Role
`Revised : 04 Aug 2019`

### Type of Role
Each settler is assigned with a [`Role`](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/person/RoleType.java) to play in mars-sim. 

| Type of Role |
| --- |
| Mayor |
| Commander |
| Sub-Commander |
| Chief of Engineering |
| Chief of Mission Planning |
| Chief of Logistics and Operations |
| Chief of Agriculture |
| Chief of Science |
| Chief of Safety and Health |
| Chief of Supply and Resources |
| Engineering Specialist |
| Mission Specialist |
| Logistic Specialist |
| Agriculture Specialist |
| Safety Specialist | 
| Science Specialist |
| Resource Specialist |

As of r4847, there are 17 types of roles : 3 heads, 7 chiefs and 7 specialists.

While the `Job` defines the kind of tasks a person will perform, the `Role` is a hierarchical position that entails special privileges as well extra duties and responsibilities.

### Roles in a Settlement
In a settlement with 4 or more people, a `Commander` will be appointed as the head of missions and operations. 

If a settlement has 9 or more people, it will elect a `Sub-Commander` role. 

If a settlement has 17 or more people, it will elect `Division chief`(s)--the exact number of which is based upon the # of specialist positions and the size of the population.

The rest of the members will become `Safety Specialist`, `Engineering Specialist` `Resource Specialist`, `Mission Specialist`, `Logistic Specialist`, `Science Specialist` or `Agriculture Specialist`. 

Note that, as of r4847, the **3-Division** specialty scheme is no longer being used and the **7-Division** specialty scheme is being adopted. The number and the type of specialists and its corresponding division chief will be proportional to the number of population. 

| 7 Division Chiefs |
| --- |
| Chief of Engineering |
| Chief of Mission Planning |
| Chief of Logistics and Operations |
| Chief of Agriculture |
| Chief of Science |
| Chief of Safety and Health |
| Chief of Supply and Resources |

For a settlement with 51 or more people, a Mayor will be elected for administrative work. 

We have yet made use of the `President` role.

### Election
At the start of the sim, if the `Commander Mode` is chosen, players may create a commander profile. 

If `Sandbox Mode` is chosen, a settler's role will be elected by one's [skills](https://github.com/mars-sim/mars-sim/wiki/Skills) and [job](https://github.com/mars-sim/mars-sim/wiki/Jobs).

The [ChainOfCommand](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/structure/ChainOfCommand.java) class is responsible for tracking and (re-)assigning roles as well as handling the election. 

During the simulation, if a head role or a chief role is vacated (e.g. if someone passes away), it will be re-elected automatically.
