# Jobs
`Revised : 22 Aug 2019`

A job is like a profession or a specialty. It determines the type of tasks that a settler would and would NOT perform. 

While each settler is initially assigned a particular job at the beginning of a new simulation (With the exception of the settlers in the `Alpha Crew` roster), players can request changing one's job manually during the simulation.


There is a total of 17 types of Jobs as follows : 

| Type of Jobs |
| --- |
| Architect |
| Areologist |
| Astronomer |
| Biologist |
| Botanist |
| Chef |
| Chemist |
| Doctor |
| Engineer |
| Mathematician |
| Meteorologist |
| Physicist |
| Pilot |
| Politician* |
| Reporter |
| Technician |
| Trader|

> Note : The `Politician` Job is for the Mayor/President of a large settlement only.

The settlement automatically prioritizes what jobs and how many slots are needed based upon the following 2 criteria :  
(1). The capability of a settler
(2). The need of the settlement

The *capability score* is based on the natural attributes as well as the skill subject and level of a person. 

e.g. In case of the `Areologist` job, a person's capability score is the weighted sum of his `Areology` Skill level, `Academic Aptitude` and `Experience Aptitude` points.

> Note that the `JobManager` class is responsible for computing the *Job Prospect* score on each settler. 

mars-sim will calculate and select the candidate who has the BEST *Job Prospect* score in every job.

No doubt, the settlement's need of a job fluctuates over time. There are times When the settlement has a urgent need for a particular task to be performed. The *settlement need score* will go up, selecting those who have the best skills to perform that task.

e.g. In case of the `Areologist` job, the need score is based on the # of lab and its tech level, as well as any active **Areology Research** in the labs (including the rover's makeshift labs) and the number of on-going **Areology Missions**.

