# Role
`Revised : 04 Dec 2018`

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
| Engineering Specialist |
| Mission Specialist |
| Logistic Specialist |
| Agriculture Specialist |
| Safety Specialist | 
| Science Specialist |
| Resource Specialist |

The role of a person is determined by (1) one's job and (2) one's skill level.

In every settlement, there is a `Commander` who is the head of operations. 

If a settlement has 12 or more people, it will elect a `Sub-Commander` role as well as a list of chiefs.  

For a settlement with 12 or more people, the **3-Division** specialty scheme is adopted. There will be 3 chiefs elected. 

The rest of the members will be assigned as `Safety Specialist`, `Engineering Specialist` and `Resource Specialist`.

For a settlement with 48 people, a mayor will be elected for administrative work. Also, a **7-Division** scheme will be utilized. There will be 7 chiefs elected.

The rest of the members will be `Safety Specialist`, `Engineering Specialist` `Resource Specialist`, `Mission Specialist`, `Logistic Specialist`, `Science Specialist` and `Agriculture Specialist`. 

You will find the [ChainOfCommand](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/structure/ChainOfCommand.java) class having to do with tracking and (re-)assigning these roles.

We have yet made use of the `President` role yet.