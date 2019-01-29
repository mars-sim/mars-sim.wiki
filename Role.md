# Role
`Revised : 28 Jan 2019`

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

As of v3.1.0, there are 17 types of roles : 3 heads, 7 chiefs and 7 specialists.

While the `Job` defines the kind of tasks a person will perform, the `Role` is a hierarchical position that entails special privileges as well extra duties and responsibilities.

### Election
With the exception of the commander, which players may freely choose to appoint, all roles are elected based upon a person's stated [job](https://github.com/mars-sim/mars-sim/wiki/Jobs) position and [skills](https://github.com/mars-sim/mars-sim/wiki/Skills). 

The first election process takes place at the start of the sim. if a head role or a chief role is vacated (e.g. if someone passes away), it will be re-elected automatically.

### Roles in a Settlement
In a settlement with 4 or more people, a `Commander` will be appointed as the head of missions and operations. 

Therefore, other than the chiefs, rest of the members will be `Safety Specialist`, `Engineering Specialist` `Resource Specialist`, `Mission Specialist`, `Logistic Specialist`, `Science Specialist` and `Agriculture Specialist`. 

If a settlement has 9 or more people, it will elect a `Sub-Commander` role. 

If a settlement has 17 or more people, it will elect a list of chiefs. 

As of r4847, a **7-Division** specialty scheme is adopted, which means that there are 7 types of specialists available at the start of a settlement. 

| 7 Division Chiefs |
| --- |
| Chief of Engineering |
| Chief of Mission Planning |
| Chief of Logistics and Operations |
| Chief of Agriculture |
| Chief of Science |
| Chief of Safety and Health |
| Chief of Supply and Resources |

For a settlement with 51 or more people, a mayor will be elected for administrative work. 

You will find the [ChainOfCommand](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/structure/ChainOfCommand.java) class having to do with tracking and (re-)assigning these roles.

We have yet made use of the `President` role yet.