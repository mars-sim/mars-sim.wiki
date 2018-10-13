# Role
`Revised : 12 Oct 2018`

Each settler is assigned with a [`Role`](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/person/RoleType.java) to play in mars-sim. 

While the `Job` defines the kind of tasks a person will perform, the `Role` of a person is a special privilege that entitles a person to do certain things.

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

The role of a person is determined by both the Job he is holding as well as the type of skills and the level of thoses skills he possesses.

For a 4-person settlement, we use the 3-Division specialty scheme. One person will be assigned as the `Commander`, while the other 3 members will be assigned as `Safety Specialist`, a `Engineering Specialist` and a `Resource Specialist`.

For a settlement with 48 people, the 7-Division scheme will be utilized.  In addition to the 3 initial specialist roles, 4 more are added, namely, `Mission Specialist`, `Logistic Specialist`, `Science Specialist` and `Agriculture Specialist`. 

For 24+ people, a settlement will elect a `Sub-Commander` role as well as a list of chiefs.  

You will find the [ChainOfCommand](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/structure/ChainOfCommand.java) class having to do with (re-)assigning these roles.
