# Role
`Revised : 19 Sep 2019`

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

> Note that a division chief is the one best fitted within its specialist role.

The rest of the members will fill up to be one of the 7 specialist.

| 7 Division Chiefs |
| --- |
| Chief of Engineering |
| Chief of Mission Planning |
| Chief of Logistics and Operations |
| Chief of Agriculture |
| Chief of Science |
| Chief of Safety and Health |
| Chief of Supply and Resources |

As of r4847, the **3-Division** specialty scheme is no longer being used and the **7-Division** specialty scheme is being adopted. The number and the type of specialists and its corresponding division chief will be proportional to the number of population. 

For a settlement with 51 or more people, a Mayor will be elected for administrative work. 

> Note: The role of a `President` is in `RoleType` class but has NOT been put into use.

### Role Election

The [ChainOfCommand](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/structure/ChainOfCommand.java) class is responsible for tracking and (re-)assigning roles as well as handling the election. 

At the start of the sim, if the `Commander Mode` is chosen, players may create a commander profile and designate a commander manually.

If `Sandbox Mode` is chosen, a settler who has the best *Role Prospect Score* of a role will be elected. 

During the simulation, if a head role or a chief role is vacated (e.g. if someone passes away), it will be re-elected automatically.


### Role Prospect

Note that [RoleUtil](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/person/ai/role/RoleUtil.java) is responsible for calculating the *Role Prospect Score* of a person on each specialist role.

See the method `findBestRole()` [here](https://github.com/mars-sim/mars-sim/blob/2cd8a4e98b73825e36ca3132e39b8c23685f745c/mars-sim-core/src/main/java/org/mars_sim/msp/core/person/ai/role/RoleUtil.java#L70-L96) in `RoleUtil`

### Prior Training

A person's [job](https://github.com/mars-sim/mars-sim/wiki/Jobs) primarily affects one's role. Behind, a person's *Prior Training* would modify this score.


