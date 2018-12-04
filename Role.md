# Role
`Revised : 04 Dec 2018`

### Type of Role
Each settler is assigned with a [`Role`](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/person/RoleType.java) to play in mars-sim. 

| Type of Role |
| --- |
| President |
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

As of v3.1.0, there are 3 heads, 7 chiefs and 7 specialists.

While the `Job` defines the kind of tasks a person will perform, the `Role` is a hierarchical position that entails special privileges as well extra duties and responsibilities.

### Election
With the exception of the commander, which players may freely choose to appoint, all roles are elected based upon a person's stated [job](https://github.com/mars-sim/mars-sim/wiki/Jobs) position and [skills](https://github.com/mars-sim/mars-sim/wiki/Skills). 

The first election process takes place at the start of the sim. if a head role or a chief role is vacated (e.g. if someone passes away), it will be re-elected automatically.

### Roles in a Settlement
In every settlement, there is a `Commander` who is the head of operations. 

Except the chiefs, the rest of the members will be assigned as `Safety Specialist`, `Engineering Specialist` and `Resource Specialist`.

If a settlement has **12 or more** people, it will elect a `Sub-Commander` role as well as a list of chiefs. In this settlement, a **3-Division** specialty scheme is adopted, which means that there will be 3 chiefs elected. 

| 3 Divisions |
| --- |
| Chief of Engineering |
| Chief of Safety and Health |
| Chief of Supply and Resources |

The rest of the members will be assigned as `Safety Specialist`, `Engineering Specialist` and `Resource Specialist`.

For a settlement with 48 people, a mayor will be elected for administrative work. Also, a **7-Division** scheme will be utilized. There will be 7 chiefs elected.

| 7 Divisions |
| --- |
| Chief of Engineering |
| Chief of Mission Planning |
| Chief of Logistics and Operations |
| Chief of Agriculture |
| Chief of Science |
| Chief of Safety and Health |
| Chief of Supply and Resources |

The rest of the members will be `Safety Specialist`, `Engineering Specialist` `Resource Specialist`, `Mission Specialist`, `Logistic Specialist`, `Science Specialist` and `Agriculture Specialist`. 

You will find the [ChainOfCommand](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/structure/ChainOfCommand.java) class having to do with tracking and (re-)assigning these roles.

We have yet made use of the `President` role yet.